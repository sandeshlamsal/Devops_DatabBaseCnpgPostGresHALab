# Step-by-Step: CloudNativePG Backup and Restore with Garage S3

**Status:** Manual physical backup, one-time ScheduledBackup execution, isolated physical restore, and PITR-01 PASSED. The temporary ScheduledBackup was deleted after its successful run; no recurring schedule is currently installed. WAL continuity remains PARTIAL / NOT ACCEPTED; measured RPO/RTO and independent off-Mac DR are NOT RUN.  
**Observed implementation date:** 23 December 2026 UTC.  
**Versions:** K3s v1.37.4+k3s1; CloudNativePG operator 1.31.0; PostgreSQL 19.0; Garage 2.6.0; Barman Cloud CNPG-I plugin 0.16.0.

This runbook records the implementation that was actually tested. Commands run on the Mac host unless noted. SSH alias k3s-server reaches the K3s server VM; sudo -n kubectl is the configured non-interactive kubectl command.

> Safety: The procedure creates backup resources and a separate restore cluster. It does not require deleting, stopping, promoting, or modifying the source cluster. Never run cleanup commands against postgres-ha. Never print, paste, or commit credentials. Do not enable shell tracing while handling credentials.

## 1. Architecture and lab values

~~~text
Intel MacBook Pro
+-- Docker Desktop
|   +-- Garage v2.6.0, container garage-s3
|       +-- S3 endpoint http://172.16.204.1:3900
|       +-- bucket cnpg-backups
|       +-- data ~/garage-s3/data
|       +-- metadata ~/garage-s3/meta
+-- VMware network 172.16.204.0/24
    +-- K3s server 172.16.204.133
    +-- worker1 172.16.204.134
    +-- worker2 172.16.204.135
    +-- worker3 172.16.204.136
        +-- source CNPG Cluster postgres-ha (3 instances)
        +-- recovery CNPG Cluster postgres-restore-test (1 instance)
~~~

| Component | Verified value |
|---|---|
| Source namespace/cluster | postgres-db / postgres-ha |
| Source cluster state | Healthy, 3/3 Ready |
| Source primary at final capture | postgres-ha-2 |
| PostgreSQL image | ghcr.io/cloudnative-pg/postgresql:19.0-system-trixie |
| Garage image/container | dxflrs/garage:v2.6.0 / garage-s3 |
| S3 endpoint/bucket/region | http://172.16.204.1:3900 / cnpg-backups / garage |
| Plugin | barman-cloud.cloudnative-pg.io v0.16.0 |
| Plugin Deployment | cnpg-system/barman-cloud, 1/1 |
| ObjectStore | postgres-db/garage-store |
| Credentials Secret | postgres-db/garage-s3-credentials |
| Restore cluster | postgres-db/postgres-restore-test, healthy 1/1 |

All VMs and Garage run on the same physical Mac. This is a lab workflow, not independent-site disaster recovery.

## 2. Prerequisites and read-only preflight

Prerequisites:
- Garage is running; bucket cnpg-backups exists; endpoint is reachable from the VMware network.
- A dedicated least-privilege Garage key exists for the bucket.
- Secret postgres-db/garage-s3-credentials exists with keys ACCESS_KEY_ID, ACCESS_SECRET_KEY, REGION; region value is garage.
- cert-manager 1.22.0 and Barman Cloud plugin 0.16.0 are installed; plugin certificates are Ready.
- ObjectStore garage-store exists.
- Source Cluster postgres-ha is healthy and has the Barman plugin configured as WAL archiver.

The Garage deployment and authenticated S3 smoke test are documented in the companion design and implementation-log documents.

Run preflight:

~~~bash
ssh k3s-server '
echo "===== NODES ====="
sudo -n kubectl get nodes -o wide
echo "===== OPERATOR / PLUGIN ====="
sudo -n kubectl get deployments,pods -n cnpg-system -o wide
echo "===== SOURCE CLUSTER ====="
sudo -n kubectl get cluster postgres-ha -n postgres-db
echo "===== DATABASE PODS / PVCs ====="
sudo -n kubectl get pods,pvc -n postgres-db -o wide
echo "===== OBJECT STORE ====="
sudo -n kubectl get objectstore garage-store -n postgres-db
echo "===== SECRET KEY NAMES ONLY ====="
sudo -n kubectl get secret garage-s3-credentials -n postgres-db \
  -o go-template="{{range $k,$v := .data}}{{printf \"%s\\n\" $k}}{{end}}"
'
~~~

Proceed only if the source cluster is healthy (3 instances, 3 ready). Never display Secret data.

## 3. ObjectStore configuration

The existing ObjectStore references Secret key names, not credential values. Verified configuration:

~~~yaml
apiVersion: barmancloud.cnpg.io/v1
kind: ObjectStore
metadata:
  name: garage-store
  namespace: postgres-db
spec:
  configuration:
    destinationPath: "s3://cnpg-backups/postgres-ha"
    endpointURL: "http://172.16.204.1:3900"
    s3AddressingStyle: path
    s3Credentials:
      accessKeyId:
        name: garage-s3-credentials
        key: ACCESS_KEY_ID
      secretAccessKey:
        name: garage-s3-credentials
        key: ACCESS_SECRET_KEY
      region:
        name: garage-s3-credentials
        key: REGION
    wal:
      compression: gzip
    data:
      compression: gzip
~~~

Apply/reconcile from the Mac:

~~~bash
ssh k3s-server 'sudo -n kubectl apply -f -' <<'YAML'
apiVersion: barmancloud.cnpg.io/v1
kind: ObjectStore
metadata:
  name: garage-store
  namespace: postgres-db
spec:
  configuration:
    destinationPath: "s3://cnpg-backups/postgres-ha"
    endpointURL: "http://172.16.204.1:3900"
    s3AddressingStyle: path
    s3Credentials:
      accessKeyId:
        name: garage-s3-credentials
        key: ACCESS_KEY_ID
      secretAccessKey:
        name: garage-s3-credentials
        key: ACCESS_SECRET_KEY
      region:
        name: garage-s3-credentials
        key: REGION
    wal:
      compression: gzip
    data:
      compression: gzip
YAML
~~~

Verify:

~~~bash
ssh k3s-server 'sudo -n kubectl get objectstore garage-store -n postgres-db -o yaml'
~~~

The source Cluster plugin configuration used in this lab:

~~~yaml
spec:
  plugins:
    - name: barman-cloud.cloudnative-pg.io
      enabled: true
      isWALArchiver: true
      parameters:
        barmanObjectName: garage-store
~~~

Do not replace the entire spec.plugins list on an existing cluster without checking for other plugin entries. The source cluster was already configured before backup creation.

## 4. Verify WAL archiving

A base backup alone does not provide point-in-time recovery. PostgreSQL WAL generated after the base backup is required to replay changes.

Find the current primary:

~~~bash
ssh k3s-server 'sudo -n kubectl get cluster postgres-ha -n postgres-db -o jsonpath="{.status.currentPrimary}{\"\\n\"}"'
~~~

Use that Pod name in this query. At final evidence capture the primary was postgres-ha-2:

~~~bash
ssh k3s-server '
sudo -n kubectl exec -n postgres-db postgres-ha-2 -c postgres -- \
  psql -U postgres -d postgres -x -c "
    SELECT archived_count, last_archived_wal, last_archived_time,
           failed_count, last_failed_wal, last_failed_time
    FROM pg_stat_archiver;
  "
'
~~~

Previously observed: archived_count=10; last archived WAL 000000020000000000000010; failed_count=6. Those failures predated the successful archive event. Barman logged a successful archive, and this object was independently listed in Garage:

~~~text
postgres-ha/postgres-ha/wals/0000000200000000/000000020000000000000010.gz
~~~

This verifies at least one WAL upload, not uninterrupted archiving over time. Continue monitoring counters and object arrival.

## 5. Create a manual physical backup

Create the Backup resource:

~~~bash
ssh k3s-server 'sudo -n kubectl apply -f -' <<'YAML'
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata:
  name: postgres-ha-first-manual
  namespace: postgres-db
spec:
  cluster:
    name: postgres-ha
  method: plugin
  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io
YAML
~~~

Watch the Backup:

~~~bash
ssh k3s-server 'sudo -n kubectl get backup postgres-ha-first-manual -n postgres-db -w'
~~~

Inspect events/details:

~~~bash
ssh k3s-server 'sudo -n kubectl describe backup postgres-ha-first-manual -n postgres-db'
~~~

Wait for phase completed. A phase of started is not success. If still running, inspect the selected instance's plugin logs; do not create duplicate Backup resources.

### 5.1 Completed backup evidence

| Field | Verified value |
|---|---|
| Backup resource | postgres-ha-first-manual |
| Cluster / method | postgres-ha / plugin |
| Phase | completed |
| Backup ID | 20261223T044243 |
| Backup name | backup-20261223044242 |
| PostgreSQL major version | 19 |
| Timeline / online | 2 / true |
| Begin LSN / WAL | 0/11004778 / 000000020000000000000011 |
| End LSN / WAL | 0/120000E0 / 000000020000000000000012 |
| Start / stop | 2026-12-23T04:42:43Z / 2026-12-23T04:42:49Z |
| Plugin version | 0.16.0 |

The plugin logs reported Completed barman-cloud-backup and Backup completed.

### 5.2 Independently list backup objects in Garage

Export the workload credentials from the Kubernetes Secret into the current Mac terminal session. Values are not printed. Do not enable shell tracing.

~~~bash
set +x
export AWS_ACCESS_KEY_ID="$(
  ssh k3s-server \
    "sudo -n kubectl get secret garage-s3-credentials -n postgres-db \
    -o jsonpath='{.data.ACCESS_KEY_ID}' | base64 -d"
)"
export AWS_SECRET_ACCESS_KEY="$(
  ssh k3s-server \
    "sudo -n kubectl get secret garage-s3-credentials -n postgres-db \
    -o jsonpath='{.data.ACCESS_SECRET_KEY}' | base64 -d"
)"
export AWS_DEFAULT_REGION="$(
  ssh k3s-server \
    "sudo -n kubectl get secret garage-s3-credentials -n postgres-db \
    -o jsonpath='{.data.REGION}' | base64 -d"
)"
~~~

List:

~~~bash
aws s3 ls s3://cnpg-backups/postgres-ha/ \
  --endpoint-url http://172.16.204.1:3900 \
  --recursive
~~~

Observed objects:

~~~text
postgres-ha/postgres-ha/base/20261223T044243/backup.info
postgres-ha/postgres-ha/base/20261223T044243/data.tar.gz
postgres-ha/postgres-ha/wals/0000000200000000/000000020000000000000010.gz
postgres-ha/postgres-ha/wals/0000000200000000/000000020000000000000011.gz
postgres-ha/postgres-ha/wals/0000000200000000/000000020000000000000012.gz
~~~

Five objects, approximately 4.0 MiB total. The base backup consists of backup.info and data.tar.gz; three WAL objects were also present. Later backup sizes will differ.

Acceptance: Backup phase completed, backup ID present, and both backup.info and data.tar.gz visible in Garage. Record the actual ID; never guess it in the recovery manifest.

## 6. Configure scheduled backups

Only after manual backup completion and object verification, create:

~~~bash
ssh k3s-server 'sudo -n kubectl apply -f -' <<'YAML'
apiVersion: postgresql.cnpg.io/v1
kind: ScheduledBackup
metadata:
  name: postgres-ha-daily
  namespace: postgres-db
spec:
  schedule: "0 0 2 * * *"
  backupOwnerReference: self
  cluster:
    name: postgres-ha
  method: plugin
  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io
  target: prefer-standby
YAML
~~~

Verify:

~~~bash
ssh k3s-server 'sudo -n kubectl get scheduledbackup postgres-ha-daily -n postgres-db -o yaml'
~~~

CNPG's six-field schedule is seconds, minutes, hours, day, month, weekday. The expression 0 0 2 * * * means daily at 02:00:00 UTC. prefer-standby asks CNPG to prefer a standby when possible.

**Earlier pre-execution observation:** resource `postgres-db/postgres-ha-daily` used the plugin method, target `prefer-standby`, and `backupOwnerReference: self`. At that snapshot no scheduled Backup had completed and the next run was due later. The subsequent one-time trigger, completed Backup, and deletion of the temporary schedule are recorded in the execution evidence below; no recurring schedule remains.

## 7. Restore into a separate cluster

Never restore over postgres-ha. Create a different Cluster with its own PVC. One instance keeps the lab footprint small.

Recovery manifest requirements:
- bootstrap.recovery.source is postgres-ha;
- recoveryTarget.backupID is the exact ID from the completed Backup;
- externalClusters identifies the Barman plugin, ObjectStore, and original server name;
- spec.plugins keeps the plugin volume in the Pod specification;
- isWALArchiver is false because this is the restore target, not the original WAL archive writer.

Apply:

~~~bash
ssh k3s-server 'sudo -n kubectl apply -f -' <<'YAML'
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: postgres-restore-test
  namespace: postgres-db
spec:
  instances: 1
  imageName: ghcr.io/cloudnative-pg/postgresql:19.0-system-trixie
  storage:
    storageClass: local-path
    size: 5Gi
  bootstrap:
    recovery:
      source: postgres-ha
      recoveryTarget:
        backupID: "20261223T044243"
  externalClusters:
    - name: postgres-ha
      plugin:
        name: barman-cloud.cloudnative-pg.io
        parameters:
          barmanObjectName: garage-store
          serverName: postgres-ha
  plugins:
    - name: barman-cloud.cloudnative-pg.io
      enabled: true
      isWALArchiver: false
      parameters:
        barmanObjectName: garage-store
YAML
~~~

Replace the example backup ID with the exact ID being restored. Keep serverName aligned with the original Barman backup name. This manifest does not modify the source Cluster.

Watch recovery:

~~~bash
ssh k3s-server 'sudo -n kubectl get cluster postgres-restore-test -n postgres-db -w'
~~~

If it does not become healthy, inspect:

~~~bash
ssh k3s-server '
sudo -n kubectl get pods,pvc -n postgres-db -o wide
sudo -n kubectl describe cluster postgres-restore-test -n postgres-db
sudo -n kubectl describe pod postgres-restore-test-1 -n postgres-db
sudo -n kubectl logs postgres-restore-test-1 -n postgres-db -c postgres --tail=100
'
~~~

Observed recovery result: postgres-restore-test reached Cluster in healthy state, 1 instance / 1 Ready. Pod postgres-restore-test-1 was 2/2 Running with zero restarts at final evidence capture.

### 7.1 Plugin-volume reconciliation issue

During the first restore attempt, the plugin init container populated the plugin volume, but the recovery Cluster initially omitted spec.plugins. CNPG reported PodSpec drift: original and target PodSpec differ in volumes; element plugins has been removed. The instance restarted.

The fix was to declare the Barman plugin in the recovery Cluster spec.plugins with enabled true and isWALArchiver false. This retains the plugin volume and makes the plugin available for recovery without configuring the restored cluster as a WAL archive writer. Do not remove this declaration unless the plugin and PodSpec behavior have been deliberately redesigned and tested.

## 8. Verify restored database and application data

Compare server role/version and database list. At the time of the test source primary was postgres-ha-2:

~~~bash
ssh k3s-server '
for POD in postgres-ha-2 postgres-restore-test-1; do
  echo
  echo "===== $POD : SERVER ====="
  sudo -n kubectl exec -n postgres-db "$POD" -- \
    psql -U postgres -d postgres -P pager=off -c \
    "SELECT current_database(),
            pg_is_in_recovery(),
            current_setting('\''server_version'\'') AS version;"
  echo
  echo "===== $POD : DATABASES ====="
  sudo -n kubectl exec -n postgres-db "$POD" -- \
    psql -U postgres -d postgres -P pager=off -c \
    "SELECT datname FROM pg_database
     WHERE datallowconn = true ORDER BY datname;"
done
'
~~~

Interpretation: pg_is_in_recovery() = false on the restored instance means it completed recovery and is now a primary. Version and expected database names should match the source.

Compare application tables:

~~~bash
ssh k3s-server '
for POD in postgres-ha-2 postgres-restore-test-1; do
  echo
  echo "===== $POD : ha_lab_test ====="
  sudo -n kubectl exec -n postgres-db "$POD" -- \
    psql -U postgres -d app -P pager=off -c "TABLE public.ha_lab_test;"
  echo
  echo "===== $POD : ha_failover_test ====="
  sudo -n kubectl exec -n postgres-db "$POD" -- \
    psql -U postgres -d app -P pager=off -c "TABLE public.ha_failover_test;"
done
'
~~~

Observed exact matching rows and timestamps:

**public.ha_lab_test**

| id | message | created_at |
|---:|---|---|
| 1 | CNPG replication test | 2026-12-21 20:48:52.186907+00 |

**public.ha_failover_test**

| id | test_name | created_at |
|---:|---|---|
| 1 | worker1-down-test | 2026-12-22 01:30:12.582563+00 |

Both clusters listed databases app, postgres, template1 and these two application tables. Both reported PostgreSQL 19.0 and pg_is_in_recovery() = false.

### 8.1 Final evidence capture

~~~bash
ssh k3s-server '
echo "===== SOURCE CLUSTER ====="
sudo -n kubectl get cluster postgres-ha -n postgres-db
echo "===== RESTORE CLUSTER ====="
sudo -n kubectl get cluster postgres-restore-test -n postgres-db
echo "===== MANUAL BACKUP ====="
sudo -n kubectl get backup postgres-ha-first-manual -n postgres-db -o wide
echo "===== OBJECT STORE ====="
sudo -n kubectl get objectstore garage-store -n postgres-db
echo "===== SCHEDULED BACKUP ====="
sudo -n kubectl get scheduledbackup postgres-ha-daily -n postgres-db -o yaml
echo "===== DATABASE PODS ====="
sudo -n kubectl get pods -n postgres-db -o wide
'
~~~

Observed final state at the backup checkpoint: source healthy 3/3; physical restore healthy 1/1; manual Backup completed; ObjectStore present; the one-time ScheduledBackup Backup resource completed with ID `20261223T115801`; temporary ScheduledBackup deleted afterward. Subsequent PITR validation created `postgres-pitr-test`, also healthy 1/1. Current live primary can change; query it before operations.

## 9. Acceptance criteria

| Test | Acceptance criterion | Result |
|---|---|---|
| S3-01 | Garage reachable and bucket exists | PASS |
| S3-02 | Authenticated Pod upload/download/content-check/delete | PASS |
| CNPG-01 | Plugin and certificates ready | PASS |
| WAL-01 | Barman archives WAL and object visible in Garage | PASS (at least one object; continuity monitoring remains) |
| BAK-01 | Manual Backup phase completed | PASS |
| BAK-02 | Backup metadata and data archive visible in Garage | PASS |
| SCH-01 | One-time ScheduledBackup execution | PASS — Backup `postgres-ha-daily-20261223115800` completed with backup ID `20261223T115801`; temporary schedule then deleted. |
| SCH-02 | Recurring ScheduledBackup remains installed and executes on cadence | NOT CONFIGURED — no recurring ScheduledBackup currently exists. |
| RST-01 | Separate recovery Cluster healthy | PASS |
| RST-02 | Restored application rows match source | PASS |
| PITR-01 | Restore to selected timestamp and verify boundary | PASS — isolated restore at `2026-12-23T12:11:45Z`; before-target marker present and after-target marker absent. |

**Milestone:** S3-compatible manual physical backup, one-time ScheduledBackup execution, isolated physical restore, and one PITR target are verified. Sustained WAL continuity, measured RPO/RTO, and independent-site DR are not verified.

## 10. Troubleshooting

**Backup remains started:** inspect Backup details/events; inspect plugin-barman-cloud logs on the instance selected by Backup status; check source Cluster health, Garage reachability, Secret references, and pg_stat_archiver. Do not create duplicate Backup resources while the first is running.

~~~bash
ssh k3s-server '
sudo -n kubectl describe backup postgres-ha-first-manual -n postgres-db
sudo -n kubectl logs postgres-ha-1 -n postgres-db \
  -c plugin-barman-cloud --since=15m --tail=150
'
~~~

Use the actual instance selected by Backup status; postgres-ha-1 was selected in this lab.

**S3 listing returns AccessDenied:** the Mac AWS CLI profile may use a different Garage key. Export the same workload credentials from the Kubernetes Secret using Section 5.2. Do not print them.

**Restore reports plugin volume removed:** confirm the recovery Cluster declares the Barman plugin in spec.plugins with enabled true, isWALArchiver false, and garage-store.

**Restore does not become healthy:** inspect Cluster conditions, Pod events, init-container logs, PostgreSQL logs, and plugin logs. Confirm backup ID, original server path, and the restore Cluster's own PVC.

## 11. Lab facts versus production guidance

### Implemented and verified
- Garage v2.6.0 runs as one Docker container on the same Mac as VMware K3s.
- Garage replication factor is 1; its endpoint uses HTTP on the private VMware network.
- CNPG operator 1.31.0 and Barman Cloud plugin 0.16.0 are installed.
- Source postgres-ha has three PostgreSQL 19.0 instances using asynchronous streaming replication.
- Manual plugin-based base backup completed; ID 20261223T044243.
- Backup metadata, data archive, and WAL objects were independently listed in Garage.
- A one-time ScheduledBackup execution completed as Backup `postgres-ha-daily-20261223115800` (backup ID `20261223T115801`); the temporary ScheduledBackup resource was removed afterward. No recurring schedule is installed.
- Separate one-instance recovery cluster restored successfully.
- Restored cluster became a primary; both application tables matched source rows and timestamps.

### Not yet implemented or verified
- A recurring ScheduledBackup resource and successful repeated executions on a defined cadence.
- Sustained WAL continuity over a defined observation interval (WAL-01 remains PARTIAL / NOT ACCEPTED).
- Measured RPO and RTO.
- Independent off-Mac backup copy or failure domain.
- Garage multi-node redundancy, retention lock, and lifecycle policy.

### Production guidance — not implemented in this lab
- Use independently administered object storage in a separate account/project and physical failure domain.
- Use HTTPS/TLS for S3 traffic, private network paths, and restrictive network policy.
- Use workload identity or an approved secret manager; rotate least-privilege credentials.
- Configure retention, immutability/object lock, lifecycle, monitoring, and alerting.
- Test scheduled backups, restores, and PITR regularly; record actual RPO/RTO.
- Protect backup metadata and encryption keys; maintain recovery procedures independent of the failed database cluster.
- Do not assume asynchronous replication provides zero data loss.

## 12. PITR-01: point-in-time recovery — PASS

The PITR exercise is complete for the recorded target `2026-12-23T12:11:45Z`. The exact recovery manifest, commands, actual outputs, before/after marker validation, interpretation, and cleanup boundary are recorded in Section 14 below. This single successful target does not establish a sustained WAL recovery window or measured RPO/RTO.

## 13. Official references

- [CloudNativePG 1.31 backup documentation](https://cloudnative-pg.io/docs/1.31/backup/)
- [CloudNativePG CNPG-I plugin documentation](https://cloudnative-pg.io/documentation/current/cnpg_i/)
- [Barman Cloud CNPG-I plugin](https://cloudnative-pg.io/plugin-barman-cloud/docs/intro/)
- [Barman Cloud object-store configuration](https://cloudnative-pg.io/plugin-barman-cloud/docs/object_stores/)
- [Garage documentation](https://garagehq.deuxfleurs.fr/documentation/)
- [Garage quick start](https://garagehq.deuxfleurs.fr/documentation/quick-start/)


## PITR-01 — Point-in-time recovery to 2026-12-23T12:11:45Z

**Result: PASS — recovery boundary verified by database contents (23 December 2026 UTC).**

### Purpose and safety

Restore the source physical backup and archived WAL to a timestamp between two known marker transactions. Recovery was performed into a new Cluster, `postgres-pitr-test`, with its own 5 GiB PVC. The source `postgres-ha` and the existing `postgres-restore-test` were not modified or deleted.

### Preconditions and observed archive evidence

- Source `postgres-ha` was healthy, 3/3, with primary `postgres-ha-3`.
- Before-target marker: `pitr-marker-20261223-1212utc`, timestamp `2026-12-23 12:11:44.324934+00`.
- Target: `2026-12-23T12:11:45Z`.
- After-target marker: `pitr-after-target-20261223`, timestamp `2026-12-23 12:13:19.591136+00`.
- The after-target transaction switched WAL to LSN `0/1B0001A0`.
- Source `pg_stat_archiver` reported `archived_count=8`, last archived WAL `00000003000000000000001B`, last archived time `2026-12-23 12:13:20.790354+00`, `failed_count=1`, and last failed WAL `00000003.history`.
- Garage independently listed `postgres-ha/postgres-ha/wals/0000000300000000/00000003000000000000001B.gz`, size 16,638 bytes, last modified `2026-12-23T12:13:20.551Z`.
- The one historical timeline-history failure did not prevent subsequent timeline-3 WAL archival or this PITR recovery.

### Commands used

Marker transactions were executed against the source primary using `psql`. The after-target marker command was:

```bash
KCFG="$HOME/.kube/k3s-vmware.yaml"
kubectl --kubeconfig="$KCFG" exec -i -n postgres-db postgres-ha-3 \
  -c postgres -- psql -U postgres -d app -X -v ON_ERROR_STOP=1 <<'SQL'
INSERT INTO public.lab_pitr_markers (marker_id, note)
VALUES (
    'pitr-after-target-20261223',
    'Must NOT appear in the PITR restore targeted at 12:11:45 UTC'
)
RETURNING marker_id, created_at, note;

SELECT pg_switch_wal() AS switched_to_lsn;
SQL
```

The isolated recovery Cluster was created with:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: postgres-pitr-test
  namespace: postgres-db
spec:
  instances: 1
  imageName: ghcr.io/cloudnative-pg/postgresql:19.0-system-trixie
  storage:
    storageClass: local-path
    size: 5Gi
  plugins:
    - name: barman-cloud.cloudnative-pg.io
      enabled: true
      isWALArchiver: false
      parameters:
        barmanObjectName: garage-store
  bootstrap:
    recovery:
      source: postgres-ha
      recoveryTarget:
        targetTime: "2026-12-23T12:11:45Z"
  externalClusters:
    - name: postgres-ha
      plugin:
        name: barman-cloud.cloudnative-pg.io
        parameters:
          barmanObjectName: garage-store
          serverName: postgres-ha
YAML
```

Apply and validate:

```bash
kubectl --kubeconfig="$KCFG" apply -f - <<'YAML'
# The Cluster manifest shown above
YAML

KUBECONFIG="$KCFG" kubectl cnpg status postgres-pitr-test -n postgres-db

kubectl --kubeconfig="$KCFG" exec -n postgres-db \
  postgres-pitr-test-1 -c postgres -- \
  psql -U postgres -d app -X -c "
SELECT pg_is_in_recovery() AS is_in_recovery;
SELECT marker_id, created_at, note
FROM public.lab_pitr_markers
ORDER BY created_at;
"
```

### Actual observed output

After-target marker insertion and WAL switch:

```text
         marker_id          |          created_at           |                             note
----------------------------+-------------------------------+--------------------------------------------------------------
 pitr-after-target-20261223 | 2026-12-23 12:13:19.591136+00 | Must NOT appear in the PITR restore targeted at 12:11:45 UTC
(1 row)

INSERT 0 1
 switched_to_lsn
-----------------
 0/1B0001A0
(1 row)
```

Archive verification:

```text
 archived_count |    last_archived_wal     |      last_archived_time       | failed_count | last_failed_wal
----------------+--------------------------+-------------------------------+--------------+------------------
              8 | 00000003000000000000001B | 2026-12-23 12:13:20.790354+00 |            1 | 00000003.history
(1 row)

Key: postgres-ha/postgres-ha/wals/0000000300000000/00000003000000000000001B.gz
LastModified: 2026-12-23T12:13:20.551Z
Size: 16638
```

CNPG recovery status:

```text
Cluster Summary
Name:                     postgres-db/postgres-pitr-test
Primary instance:         postgres-pitr-test-1
Status:                   Cluster in healthy state
Instances:                1
Ready instances:          1
```

PITR boundary query:

```text
 is_in_recovery
----------------
 f
(1 row)

          marker_id           |          created_at           |              note
------------------------------+-------------------------------+---------------------------------
 pitr-marker-20261223-1212utc | 2026-12-23 12:11:44.324934+00 | PITR recovery validation marker
(1 row)
```

The after-target marker is absent from the restored result.

Final cross-cluster health check:

```text
NAME                    INSTANCES   READY   STATUS                     PRIMARY
postgres-ha             3           3       Cluster in healthy state   postgres-ha-3
postgres-pitr-test      1           1       Cluster in healthy state   postgres-pitr-test-1
postgres-restore-test   1           1       Cluster in healthy state   postgres-restore-test-1
```

All five PostgreSQL PVCs were Bound at 5 GiB. The source and earlier restore clusters remained healthy.

### Interpretation, cleanup, and result

The restored database contains the transaction committed before the requested target and excludes the transaction committed after it. `pg_is_in_recovery()=f` confirms the restored instance completed recovery and was promoted. **PITR-01 PASS.**

No cleanup was performed. Keep `postgres-pitr-test` and `postgres-restore-test` as evidence until the user explicitly requests cleanup. Independent off-Mac DR remains untested; Garage is a single-node service on the same Mac.
