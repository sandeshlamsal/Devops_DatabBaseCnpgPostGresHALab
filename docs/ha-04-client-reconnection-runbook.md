# HA-04 Runbook — PostgreSQL Client Reconnection Through CNPG Read/Write Service

**Status:** PASS. A new client connected after the controlled primary switchover, authenticated, confirmed it reached the primary, and completed a temporary-table write/read transaction followed by rollback.  
**Observed:** 23 December 2026 UTC.  
**Scope:** VMware Fusion lab; CloudNativePG 1.31.0; PostgreSQL 19.0; K3s v1.37.4+k3s1.

This runbook is specific to the implemented lab. It does not claim that an existing TCP session survives primary promotion or that this single-host lab provides physical HA.

## 1. Purpose and test boundaries

The goal is to validate the complete client path after a primary role change:

1. CNPG updates the `postgres-ha-rw` Service selector/endpoints to the promoted primary.
2. A client resolves the Service DNS name and opens a new TCP connection.
3. PostgreSQL authenticates using the application Secret.
4. The session reports `pg_is_in_recovery() = false`.
5. The client can execute a write and read through the RW Service.

This is a new-connection test after promotion. It is not a test of an existing TCP session surviving promotion, connection-pool recovery, application retry logic, or a persistent application schema write.

## 2. Implemented lab facts

| Item | Value |
|---|---|
| VMware kubeconfig on Mac | `$HOME/.kube/k3s-vmware.yaml` |
| Kubernetes namespace | `postgres-db` |
| Source CNPG Cluster | `postgres-ha` |
| RW Service | `postgres-ha-rw` |
| RW Service ClusterIP / port | `10.43.83.40:5432` |
| App database / user | `app` / `app` |
| Credential Secret | `postgres-ha-app` |
| Secret keys used | `username`, `pgpass` |
| Temporary client Pod | `cnpg-client-test` |
| PostgreSQL client image | `ghcr.io/cloudnative-pg/postgresql:19.0-system-trixie` |
| PostgreSQL client UID/GID | `26:102` |
| Password file mode | `0600` |
| Promoted primary Pod | `postgres-ha-3` |
| Endpoint / connected server IP | `10.42.4.8` |

The Mac's default kubectl context is not the VMware K3s cluster. Always set `KCFG` explicitly. The dedicated kubeconfig connects through an SSH tunnel to the VMware K3s API. If the tunnel is not active, reconnect it using the documented SSH alias before running kubectl; do not overwrite or regenerate the kubeconfig.

## 3. Safety and credential handling

- This test reads the existing application Secret but never prints credential values.
- Do not use `kubectl get secret -o yaml`, `base64 -d` to the terminal, shell tracing (`set -x`), or command-line password arguments.
- Do not place the password in a Pod manifest, shell history, or SQL command.
- The password file must be readable by the non-root PostgreSQL client and must have mode 0600.
- The temporary table is session-local and the transaction is rolled back.
- Do not delete or modify `postgres-ha`, its PVCs, or the Garage credential Secret as part of this test.

## 4. Preflight — confirm cluster and service routing

Run from the Mac:

```bash
KCFG="$HOME/.kube/k3s-vmware.yaml"

echo "===== NODES ====="
kubectl --kubeconfig="$KCFG" get nodes -o wide

echo
echo "===== SOURCE CLUSTER ====="
kubectl --kubeconfig="$KCFG" get cluster postgres-ha -n postgres-db

echo
echo "===== PRIMARY AND INSTANCES ====="
kubectl --kubeconfig="$KCFG" get pods -n postgres-db \
  -l cnpg.io/cluster=postgres-ha -o wide

echo
echo "===== RW SERVICE ====="
kubectl --kubeconfig="$KCFG" get service postgres-ha-rw \
  -n postgres-db -o wide

echo
echo "===== RW ENDPOINTS ====="
kubectl --kubeconfig="$KCFG" get endpointslice \
  -n postgres-db \
  -l kubernetes.io/service-name=postgres-ha-rw -o wide

echo
echo "===== SECRET KEY NAMES ONLY ====="
kubectl --kubeconfig="$KCFG" get secret postgres-ha-app \
  -n postgres-db -o jsonpath='{.data}' | jq 'keys'
```

Proceed only when the source Cluster is healthy and the RW Service endpoint points to the current primary. The key-name check must show `username` and `pgpass`; do not display their values.

## 5. Create the temporary PostgreSQL client Pod

The CNPG-generated `pgpass` entry is formatted for the service hostname and application connection:

- host: `postgres-ha-rw`
- port: `5432`
- database: `app`
- user: `app`

The PostgreSQL client runs as UID 26/GID 102. A Secret volume is root-owned and read-only. Mounting it directly with mode 0600 does not make it readable by UID 26. The tested solution is:
1. Mount the Secret read-only in an init container.
2. Copy the file to an `emptyDir`.
3. Set owner to 26:102 and mode to 0600.
4. Mount the copied file read-only in the client container.

Delete only the prior temporary test Pod, if present, and apply the manifest:

```bash
KCFG="$HOME/.kube/k3s-vmware.yaml"

kubectl --kubeconfig="$KCFG" delete pod cnpg-client-test \
  -n postgres-db --ignore-not-found --wait=true

cat <<'YAML' | kubectl --kubeconfig="$KCFG" apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: cnpg-client-test
  namespace: postgres-db
spec:
  restartPolicy: Never
  initContainers:
    - name: prepare-credentials
      image: busybox:1.37
      command:
        - sh
        - -c
        - cp /source/pgpass /credentials/pgpass && chown 26:102 /credentials/pgpass && chmod 0600 /credentials/pgpass
      volumeMounts:
        - name: secret-source
          mountPath: /source
          readOnly: true
        - name: credentials
          mountPath: /credentials
  containers:
    - name: client
      image: ghcr.io/cloudnative-pg/postgresql:19.0-system-trixie
      command: ["sleep", "3600"]
      env:
        - name: PGHOST
          value: postgres-ha-rw
        - name: PGPORT
          value: "5432"
        - name: PGDATABASE
          value: app
        - name: PGUSER
          valueFrom:
            secretKeyRef:
              name: postgres-ha-app
              key: username
        - name: PGPASSFILE
          value: /credentials/pgpass
      volumeMounts:
        - name: credentials
          mountPath: /credentials
          readOnly: true
  volumes:
    - name: secret-source
      secret:
        secretName: postgres-ha-app
        items:
          - key: pgpass
            path: pgpass
    - name: credentials
      emptyDir: {}
YAML

kubectl --kubeconfig="$KCFG" wait \
  --for=condition=Ready pod/cnpg-client-test \
  -n postgres-db --timeout=120s
```

The init container must complete before the client container starts. Check Pod status:

```bash
kubectl --kubeconfig="$KCFG" get pod cnpg-client-test \
  -n postgres-db -o wide

kubectl --kubeconfig="$KCFG" logs cnpg-client-test \
  -n postgres-db -c prepare-credentials
```

## 6. Validate the password file without exposing it

Check the runtime identity and file metadata:

```bash
kubectl --kubeconfig="$KCFG" exec -n postgres-db \
  cnpg-client-test -c client -- id

kubectl --kubeconfig="$KCFG" exec -n postgres-db \
  cnpg-client-test -c client -- \
  stat -c 'uid=%u gid=%g mode=%a size=%s bytes' /credentials/pgpass
```

Expected:
- Client identity: `uid=26(postgres) gid=102(postgres)`.
- Password file: `uid=26 gid=102 mode=600`.

Never print the file. If structure inspection is necessary, print only the first four colon-separated fields and whether a password field is present. Be aware that an unescaped colon in a password would change the apparent field count; do not infer credential validity solely from field count.

A Secret volume or root-owned 0600 copy may be inaccessible to the non-root client. The error `fe_sendauth: no password supplied` can therefore mean the password file was not readable, not that the database password itself is wrong.

## 7. Verify connection identity through the RW Service

```bash
kubectl --kubeconfig="$KCFG" exec -n postgres-db \
  cnpg-client-test -c client -- \
  psql -X -v ON_ERROR_STOP=1 -c \
  "SELECT inet_server_addr() AS server_ip,
          inet_server_port() AS server_port,
          pg_is_in_recovery() AS is_replica,
          current_database() AS database,
          current_user AS db_user;"
```

Acceptance:
- `server_ip` matches the endpoint for the current primary.
- `is_replica = f`.
- `database = app`.
- `db_user = app`.

Observed result after HA-03:

```text
 server_ip | is_replica | database | db_user
-----------+------------+----------+---------
 10.42.4.8 | f          | app      | app
(1 row)
```

This proves DNS/service routing, TCP connectivity, authentication, and primary identity for a new connection.

## 8. Verify a write and read without retaining data

Run a temporary-table transaction:

```bash
kubectl --kubeconfig="$KCFG" exec -n postgres-db \
  cnpg-client-test -c client -- \
  psql -X -v ON_ERROR_STOP=1 -c "
BEGIN;
CREATE TEMP TABLE ha_client_reconnect_test (
    test_id integer,
    result text,
    tested_at timestamptz
);
INSERT INTO ha_client_reconnect_test
VALUES (1, 'RW service after primary switchover', now());
SELECT * FROM ha_client_reconnect_test;
ROLLBACK;
"
```

Observed result:

```text
BEGIN
CREATE TABLE
INSERT 0 1
 test_id |               result                |           tested_at
---------+-------------------------------------+-------------------------------
       1 | RW service after primary switchover | 2026-12-23 05:47:39.079401+00
(1 row)
ROLLBACK
```

Acceptance: transaction begins; temporary table is created; one row inserts and reads back; transaction rolls back. The table is temporary and the rollback ensures no persistent application object or row is retained.

## 9. Troubleshooting

### Error: `fe_sendauth: no password supplied`

Check the environment and file metadata, without showing the password:

```bash
kubectl --kubeconfig="$KCFG" exec -n postgres-db \
  cnpg-client-test -c client -- sh -c \
  'printf "PGHOST=%s\\nPGPORT=%s\\nPGDATABASE=%s\\nPGUSER=%s\\nPGPASSFILE=%s\\n" \
   "$PGHOST" "$PGPORT" "$PGDATABASE" "$PGUSER" "$PGPASSFILE"'

kubectl --kubeconfig="$KCFG" exec -n postgres-db \
  cnpg-client-test -c client -- \
  stat -c 'uid=%u gid=%g mode=%a size=%s' "$PGPASSFILE"

kubectl --kubeconfig="$KCFG" exec -n postgres-db \
  cnpg-client-test -c client -- id
```

Confirm:
- `PGPASSFILE` is the actual libpq variable (not `PGPASSWORD_FILE`).
- The file path exists inside the client container.
- File owner matches the client UID/GID.
- Mode is exactly 0600.
- The `pgpass` entry matches host, port, database, and username. The password value must remain hidden.

### Permission denied reading the file

If `awk` or `psql` reports permission denied, compare `id` and `stat`. A root-owned file with mode 0600 cannot be read by UID 26. Correct the init container's `chown 26:102` and `chmod 0600` steps, then recreate the temporary Pod.

### RW Service endpoint is stale or absent

Inspect the current Cluster primary, Service selector, and EndpointSlice. Do not manually edit the CNPG-managed Service selector or endpoint. Resolve Cluster health/role state first.

### Authentication still fails after file access is correct

Do not print or manually copy the password. Confirm that the Secret is the application Secret for this Cluster and that the `pgpass` entry fields match the exact connection parameters. If necessary, inspect only key names and redacted fields. Do not rotate credentials as a first troubleshooting step.

## 10. Cleanup

After all evidence is captured, remove only the temporary client Pod:

```bash
kubectl --kubeconfig="$KCFG" delete pod cnpg-client-test \
  -n postgres-db --wait=true
```

This does not delete or modify the CNPG Cluster, application Secret, Services, PVCs, or backup configuration. Keep the Pod until the test evidence has been recorded if additional troubleshooting is needed.

## 11. Verified result and limitations

### Implemented and verified in this lab

- CNPG's RW Service selected the promoted primary after HA-03.
- EndpointSlice contained the primary endpoint `10.42.4.8`.
- A fresh PostgreSQL client Pod connected using DNS name `postgres-ha-rw`.
- Authentication succeeded as database user `app`.
- The server reported `pg_is_in_recovery() = false`.
- A temporary table write/read succeeded and was rolled back.
- Password file was owned by UID 26/GID 102 and mode 0600.

### Not tested or not claimed

- An existing TCP session surviving promotion.
- Application connection-pool behavior, retry/backoff, or request replay.
- Persistent application table write privileges and application schema authorization.
- Automatic primary failover after a worker or VM outage (tracked separately as HA-02).
- Zero RPO or a measured RTO.
- Physical-host or site-level HA; all VMware VMs and Garage share one Mac.

## 12. Production guidance — not implemented in this lab

- Applications should use the CNPG read/write Service DNS name rather than a Pod IP.
- Applications should expect connections to break during primary changes and reconnect with bounded retry/backoff and safe transaction retry semantics.
- Use TLS with certificate validation, connection-pool health checks, timeouts, and observability.
- Validate idempotency before retrying writes; do not blindly replay a transaction whose commit outcome is unknown.
- Define and test RPO/RTO based on synchronous/asynchronous replication and failure-domain design.
- Use an independently hosted Kubernetes and storage platform for production HA.

## 13. Related records

- [VMware HA test log](vmware-k3s-ha-test-log.md)
- [Garage + Barman Cloud backup/restore runbook](postgres-garage-barman-cloud-backup-restore-runbook.md)
- [Mac / VMware / Docker resource sizing](mac-vmware-docker-resource-sizing.md)
