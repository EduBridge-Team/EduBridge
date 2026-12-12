# EduBridge disaster recovery runbook

> **Status:** Database-level recovery from the independent backup VM is verified. Full application failover is **not yet verified or approved**.
>
> **Evidence window:** 2026-11-29 UTC.  
> **Documented:** 2026-11-30.  
> **Owners / approvers:** Must be assigned by the service owner before a real incident.  
> **RPO / RTO:** Not yet formally approved. Do not infer service objectives from backup schedules or restore-drill duration.

This runbook is the operational companion to [Database and R2 disaster recovery](DISASTER_RECOVERY.md), [Offsite encrypted backup operations](OFFSITE_BACKUP_OPERATIONS.md), [Storage and media](STORAGE_AND_MEDIA.md), [Architecture](ARCHITECTURE.md), and [Incident response](INCIDENT_RESPONSE.md).

It records operator-provided evidence and the safe recovery sequence. It is not proof that a production failover has been performed. Re-check live host state, timers, backup freshness, permissions, and secrets before using it.

> **Current host labels (2026-12-12):** Production host `yalla-server` (proposed `primary`, not applied); recovery VM `backup` (formerly `edubridge-backup`, renamed 2026-12-10). Historical restore records below retain the hostname used at the time. Existing `edubridge-backup-*` service/timer names remain unchanged.

## 1. Recovery status and decision

### Verified

- An independent recovery VM opened the primary Restic repository on Cloudflare R2 using a separate read-only credential and a separately stored Restic password.
- The recovery VM listed the `oracle-primary` snapshots and extracted archives from snapshot `903394a2` (2026-11-29 20:09:16 UTC).
- Six PostgreSQL databases, one MariaDB database, one MongoDB database, and one Redis RDB were restored into temporary isolated instances on the recovery VM.
- The temporary database instances and test directories were stopped and removed after successful checks.
- The encrypted Google Drive copy was downloaded, decrypted in a temporary directory, and compared with the local encrypted set with zero differences.

### Not yet verified

- Rebuilding and running the complete EduBridge, Jabalia, Souq Qareeb, ChessCoach, and Yalla application stacks on the recovery VM.
- Restoring R2 media/private objects into recovery buckets and testing application authorization for those objects.
- Application login, tenant isolation, real user workflows, external integrations, DNS/TLS cutover, or failback.
- Recovery of all application secrets and encryption keys from an independently tested escrow copy.
- Approved RPO/RTO, retention objectives, and a full end-to-end disaster recovery exercise.

**Operational decision:** The recovery VM is a database and encrypted-backup recovery environment, not a proven hot standby. Do not switch production DNS or route users to it solely because the database restore tests passed.

## 2. System boundaries

EduBridge main and Jabalia are separate production deployments. They share application code, but have separate PostgreSQL data, credentials, runtime services, and R2 buckets. A database dump does not contain R2 media or private objects.

The current documented production topology is:

- Cloudflare in front of the Oracle-hosted origin and Caddy.
- Main web/API containers bound to localhost, with PostgreSQL private to its Docker network.
- Jabalia has its own API/web containers, PostgreSQL data, secrets, and object-storage buckets.
- The independent backup VM stores encrypted offsite copies and has read-only access to the primary Restic repository and the configured R2 source buckets.

Current host labels are `yalla-server` (production; proposed `primary`, not applied) and `backup` (recovery/offsite backup VM; formerly `edubridge-backup`). Their live configuration is host-managed. Repository documentation does not deploy their systemd units, credentials, rclone configuration, Restic configuration, or monitoring secrets.

See [Architecture](ARCHITECTURE.md) and [Offsite backup operations](OFFSITE_BACKUP_OPERATIONS.md) for the documented storage and timer design.

## 3. Safety rules

1. Declare an incident owner and recovery approver. Record all timestamps in UTC.
2. Preserve source logs, snapshots, checksums, and backup markers before changing anything.
3. Use a new, private scratch directory and a new database/data directory for every restore drill.
4. Keep database restore instances isolated. Prefer Unix sockets with TCP disabled. If a tool requires TCP, bind only to loopback and use a unique temporary port.
5. Never restore a test archive into a production database, production Docker volume, or production object bucket.
6. Never run `docker compose down -v`, `migrate:fresh`, in-place `pg_restore`, `restic forget`, `restic prune`, or `restic unlock` as part of a routine read-only recovery check.
7. Do not remove a Restic lock unless the owner process has been conclusively shown to be absent and no Restic operation is running. A live lock is not stale.
8. Use `rclone copy`, not `rclone sync`, when recovering object data. Do not delete source or destination objects during a recovery drill.
9. Keep private student/guardian documents in private buckets. Never make a private bucket public to work around missing objects.
10. Do not place passwords, access keys, private keys, tokens, certificates, real student records, or unredacted logs in this public repository, issues, PRs, or screenshots.

## 4. Verified recovery inventory

### 4.1 Restic source snapshot

The recovery VM successfully opened the primary Restic repository with `restic --no-lock`, confirmed repository format version 1, and listed the `oracle-primary` tag. The tested snapshot was:

- Short ID: `903394a2`
- UTC time: `2026-11-29 20:09:16`
- Tag: `oracle-primary`
- Source directories included the primary host's project backups, EduBridge backups, Jabalia backups, and MongoDB backups.

Select a current snapshot during an incident. Do not assume the snapshot above is still the newest or the correct recovery point.

### 4.2 Database restore evidence

All database restores below were performed from the tested Restic snapshot into temporary isolated instances on `edubridge-backup`. Counts are point-in-time evidence, not permanent schema guarantees.

| Engine / database | Restore target used | Verified result |
|---|---|---:|
| PostgreSQL — Masari | `masari_restore` | 9 tables; 76 rows |
| PostgreSQL — Schools Main | `schools_main` | 102 tables |
| PostgreSQL — Schools Jabalia | `schools_jabalia` | 104 tables |
| PostgreSQL — EduBridge | `edubridge_restore` | 102 tables |
| PostgreSQL — Jabalia | `jabalia_restore` | 104 tables |
| PostgreSQL — ChessCoach | `chesscoach_restore` | 35 tables; 235 rows |
| MariaDB — Souq Qareeb | `souq_restore` | 61 tables; 7.50 MB reported |
| MongoDB — Yalla | `yalla` | 35 collections; 1,318 documents; 0 document failures |
| Redis — ChessCoach | temporary Redis DB 0 | 4 keys; RDB checksum valid |

The six PostgreSQL restores total **456 tables**. Together with the 61 MariaDB tables, the verified relational restore total is **517 tables**.

The MongoDB restore used MongoDB Server 8.0.38 and Database Tools 100.18.0 against a dump produced from the production MongoDB 7.0 environment. This proves that this dump restored in the tested 8.0 environment; it does **not** prove application/driver compatibility or approve a production MongoDB major-version upgrade.

The Redis RDB was generated by Redis 7.4.11 and loaded successfully with Redis 7.4.12. This proves the tested RDB compatibility and four-key recovery, not application-level Redis behavior.

### 4.3 File and encrypted offsite evidence

- The WordPress `wp-content` archive was extracted and its contents enumerated: 11,165 files.
- The Yalla uploads archive was extracted and its contents enumerated: 49 files.
- The Google Drive encrypted offsite set contained 151 encrypted files (41.806 MiB reported by rclone). All 151 were downloaded, decrypted in a temporary recovery directory, and `rclone check --download --one-way` reported zero differences and 151 matching files.
- This proves decryptability and byte equality for that dated encrypted file set. It does **not** prove that all four R2 buckets were fully restored to a new object store, that every object is represented in the inventory, or that the application can authorize and serve restored private media.

### 4.4 Recovery VM tool state recorded during the drill

The recovery VM was Ubuntu 24.04.5 LTS, x86-64. Tools available during the recorded drill:

| Component | Recorded version / state |
|---|---|
| Restic | 0.16.4 |
| PostgreSQL server/tools | 17.11 |
| MariaDB server/client | 11.4.14 |
| MongoDB server | 8.0.38 |
| MongoDB Database Tools | 100.18.0 |
| MongoDB Shell | 2.14.3 |
| Redis binaries | 7.4.12 under `/opt/redis-7.4.12/bin` |
| Docker | Not used for the recorded native database restore tests |

MariaDB and MongoDB systemd units were masked and inactive during the recorded tests. Redis was installed as standalone binaries, not as an enabled service. The temporary PostgreSQL test cluster was removed after verification. Re-check all of this before a future drill; do not assume package versions or service states remain unchanged.

## 5. Start-of-incident checklist

Record these before restoring anything:

- [ ] Incident ID, severity, incident owner, recovery operator, and approver.
- [ ] Affected deployment: main, Jabalia, or shared host/service.
- [ ] UTC incident start and last known healthy time.
- [ ] Required recovery point and approved RPO/RTO.
- [ ] Latest successful database and file backup timestamps.
- [ ] Candidate Restic snapshot ID and its UTC timestamp.
- [ ] Whether source databases are still accepting writes.
- [ ] Whether the primary host is compromised, merely unavailable, or still safe to read.
- [ ] Available recovery storage and memory.
- [ ] Required secret/key escrow availability.
- [ ] Whether the recovery VM is still isolated from production traffic.

Read-only host diagnostics (run on the relevant host):

```bash
date -u
df -h
systemctl --failed --no-pager
systemctl list-timers --all --no-pager
```

On the recovery VM, also inspect the local database tooling and PostgreSQL clusters:

```bash
pg_lsclusters
/usr/lib/postgresql/17/bin/postgres --version
mariadbd --version
mongod --version
/opt/redis-7.4.12/bin/redis-server --version
```

Do not expose personal records or credentials in diagnostic output.

## 6. Read-only access to Restic on the recovery VM

The recovery VM's Restic configuration and password file are host-managed under `~/.config/restic/`. During the recorded drill, both files had mode `600`, and the R2 credential was read-only and bucket-scoped.

Load the configuration without printing it:

```bash
set -a
source "$HOME/.config/restic/r2-readonly.env"
set +a

test -r "$RESTIC_PASSWORD_FILE"
stat -c '%a %U:%G %n' \
  "$HOME/.config/restic/r2-readonly.env" \
  "$RESTIC_PASSWORD_FILE"

restic --no-lock cat config |
  python3 -c 'import json,sys; c=json.load(sys.stdin); print("Repository format:", c.get("version"))'

restic --no-lock snapshots --tag oracle-primary --latest 10
```

Choose a snapshot only after comparing its UTC time, tags, and included paths with the incident's required recovery point. List candidate paths before extraction:

```bash
SNAPSHOT=APPROVED_FULL_SNAPSHOT_ID
restic --no-lock ls "$SNAPSHOT" /home/ubuntu/project-backups
restic --no-lock ls "$SNAPSHOT" /home/ubuntu/edubridge-backups
restic --no-lock ls "$SNAPSHOT" /home/ubuntu/jabalia-backups
restic --no-lock ls "$SNAPSHOT" /home/ubuntu/backups
```

Use the exact archive path returned by the snapshot listing. Extract only the required archive into a private scratch directory:

```bash
umask 077
STAGE="$(mktemp -d /tmp/edubridge-restore.XXXXXX)"
chmod 700 "$STAGE"

restic --no-lock dump "$SNAPSHOT" \
  "EXACT_ARCHIVE_PATH_FROM_RESTIC_LS" \
  > "$STAGE/restore.archive"

test -s "$STAGE/restore.archive"
```

Do not run `restic unlock`, `forget`, `prune`, or backup/write commands from the read-only recovery identity. Do not print the contents of either configuration file.

## 7. Isolated database restore procedures

Use the already installed recovery tools where possible. The following are procedures, not one-click failover scripts. Use a unique temporary directory and database name for each run, record the archive checksum, and remove the temporary instance only after validation.

### 7.1 PostgreSQL 17

- Confirm the archive belongs to the selected snapshot and validate its table of contents with `pg_restore --list`.
- Create a new temporary PostgreSQL 17 cluster owned by the `postgres` OS user.
- Set `listen_addresses = ''` and a private Unix socket directory. Do not expose a TCP listener.
- Create a new restore database; never reuse a production database name on a production host.
- Restore with `pg_restore --exit-on-error --single-transaction --no-owner --no-acl`.
- Verify expected table counts, valid indexes, validated constraints, database size, and non-sensitive aggregate counts.
- Stop the temporary cluster cleanly and remove only its own temporary directory.

Repository scripts `deploy/main-isolated-restore-drill.sh` and `deploy/jabalia-isolated-restore-drill.sh` describe disposable PostgreSQL drills for their documented source/archive formats. Review their prerequisites and arguments before use. The recorded PostgreSQL restore used native PostgreSQL tools rather than a Docker-based drill. Review script prerequisites before using the repository's Docker-based drills on the recovery VM.

### 7.2 MariaDB 11.4

- Validate the SQL archive and identify its intended database name.
- Initialize a fresh temporary datadir owned by the `mysql` OS user.
- Start `mariadbd` manually with `--skip-networking` and a private Unix socket. Do not start or unmask the systemd service for a routine drill.
- Run the client and admin commands as the `mysql` OS user so that the private socket permissions are respected.
- Create a new restore database, import the SQL archive, and verify the expected table count and database size.
- Shut down through the private socket, wait for the process to exit, then remove only the temporary datadir.

### 7.3 MongoDB

- Validate the gzip archive with `gzip -t`.
- Use a fresh temporary `dbPath`, owned by the `mongodb` OS user.
- Start a temporary `mongod` bound only to loopback on a unique port; never bind to `0.0.0.0` or a public interface.
- Restore with `mongorestore --gzip --archive=ARCHIVE_PATH --stopOnError`.
- Verify the expected database, collection count, aggregate document count, and index restoration. Do not print private documents.
- Stop the exact temporary process and remove only its temporary data directory.

The recorded recovery test used MongoDB 8.0.38 to restore the production 7.0-format dump. Before any production recovery, verify the chosen MongoDB target version, feature compatibility version, drivers, and application compatibility with the service owner.

### 7.4 Redis

- Validate the RDB with the matching `redis-check-rdb` binary.
- Start a temporary Redis process with `--port 0`, a private Unix socket, a dedicated data directory, and persistence settings that cannot write to the source archive.
- Verify `PING`, `DBSIZE`, and the expected keyspace count. Do not print key values.
- Shut down the temporary process and remove its own temporary directory.

The recorded test used Redis 7.4.12 to load an RDB produced by Redis 7.4.11. The upstream Redis `make test` suite was not run during the recorded source build.

## 8. Files, R2 media, and private documents

Database recovery and object recovery are separate workstreams.

### 8.1 Local file archives

- Validate WordPress archives with `tar -tzf` before extracting.
- Validate Yalla upload archives with `tar -tzf` before extracting.
- Extract into private scratch directories, not into a live web root.
- Compare expected file counts and, where available, checksums or manifests.
- Restore the database and its corresponding file archive from a coordinated recovery point. A database/file mismatch can leave references to missing files or orphaned files.

### 8.2 R2 media and private buckets

The offsite mirror covers four distinct source buckets: main media, main private files, Jabalia media, and Jabalia private files. PostgreSQL dumps do not include these objects.

For a recovery exercise:

1. Recover the encrypted rclone configuration and crypt credentials from approved, independent key escrow.
2. Download encrypted objects from Google Drive into a new private scratch directory.
3. Recreate the expected encrypted backing layout in scratch and configure a temporary crypt remote pointing only at that scratch path.
4. Decrypt and run download-based comparison against the encrypted source copy.
5. Restore objects into new, isolated recovery buckets first. Preserve each bucket's public/private classification and object metadata required by the application.
6. Compare object inventories and checksums. Do not use `rclone sync` or delete source objects.
7. Test private-object access using synthetic accounts and API authorization. Never make private student/guardian files public.
8. Obtain explicit approval before any production bucket write or DNS/application cutover.

The 151-file Google Drive decrypt/compare test is evidence for that dated encrypted set only. It is not evidence that every current R2 object was restored or that application authorization works against a restored bucket.

See [Storage and media](STORAGE_AND_MEDIA.md) and [Offsite backup operations](OFFSITE_BACKUP_OPERATIONS.md).

## 9. Application recovery and production cutover

A database restore is not a running application. Docker-based application recovery was not tested on the recovery VM during the recorded drill. Provision or approve an application-capable recovery environment before claiming application failover readiness.

Before starting an application stack:

- Identify the exact approved Git commit and deployment artifacts.
- Recover application environment files, JWT/signing keys, R2 credentials, OAuth credentials, email credentials, and other secrets from an independently tested secret escrow. Never recover them from this public repository.
- Preserve main/Jabalia tenant and bucket separation.
- Provision the required Docker/network/runtime resources on the approved recovery host.
- Restore databases and objects to isolated recovery resources first.
- Review Laravel migrations and any schema changes. The production deploy script intentionally does not run migrations automatically. Back up first and apply only reviewed migrations; never use `migrate:fresh`.
- Verify Caddy configuration, Cloudflare proxy trust, origin firewall rules, certificate validity, health endpoints, and security headers.
- Test API/web health, authorized login, role and tenant isolation, private document access, media upload/download, and critical workflows with synthetic or approved test accounts.

The current documented Cloudflare mode is **Full (strict)**. The existing Oracle deployment documentation also records an origin certificate-renewal design follow-up because a Cloudflare-only origin firewall can interfere with public ACME HTTP-01/TLS-ALPN-01 renewal. Resolve and verify the certificate plan before cutover.

DNS changes and user traffic routing require separate written approval. Do not change DNS merely because the database restore succeeded.

## 10. Cutover, monitoring, and rollback

Before cutover, the incident owner must approve:

- The exact restored snapshot and known data-loss window.
- The target host, application commit, secrets version, database endpoints, and object-store endpoints.
- The Cloudflare DNS/proxy and TLS plan.
- The write-freeze or data reconciliation plan to prevent split-brain writes.
- The validation checklist and rollback decision point.

After approved cutover:

- Verify public web and API health.
- Verify main and Jabalia tenant isolation independently.
- Verify authorized private-document access and media delivery.
- Verify database connections, queues/workers/schedulers, email/OAuth/AI integrations as applicable.
- Verify backup timers, freshness markers, external heartbeat, and failure alerts on the recovery environment.
- Record UTC cutover time, tested endpoints, results, and outstanding defects.

Rollback is not a DNS-only operation. Stop or freeze writes as approved, preserve both environments, reconcile any writes made after cutover, restore the chosen authoritative database/object state, then reverse traffic only with incident-owner approval. Do not allow both stacks to accept independent production writes.

## 11. Known operational caveats and open actions

The following were visible in the operator-provided evidence and must be rechecked:

1. **Local backup cleanup is temporarily non-destructive.** On the primary host, the project backup script's `-mtime +7 -delete` action was changed to `-mtime +7 -print` on 2026-11-29. Old local files are therefore listed, not deleted. This avoids premature deletion while offsite coverage is being verified but can increase disk usage. Approve and test a retention policy before re-enabling deletion.
2. **Retention is not fully signed off.** The Masari Restic retention audit ran as a dry-run and reported that no snapshots were deleted. This is not proof of a global R2 lifecycle policy or a tested retention/restore window. Do not run `forget` or `prune` as part of this runbook.
3. **Monitoring service follow-up.** `unified-monitoring-agent_restarter.service` appeared in a failed-unit listing during the 2026-11-29 investigation. Its current state was not reverified in the recorded recovery drill. Recheck it and document resolution.
4. **Application secrets and key escrow.** Restic read-only access and the Restic password were proven on the recovery VM. Full recovery of all application secrets and the external GPG/crypt key escrow was not demonstrated.
5. **Object recovery.** The encrypted Google Drive set was decrypted and byte-checked, but a complete restore of all main/Jabalia media/private objects into recovery buckets and application authorization checks remains outstanding.
6. **Application failover.** No full Docker/application deployment, DNS change, Cloudflare cutover, user login, or failback was tested.
7. **Version compatibility.** MongoDB restore was tested on 8.0.38 against a 7.0 dump; application compatibility is unverified. Redis RDB compatibility was tested on 7.4.12 against a 7.4.11 RDB; application behavior is unverified.
8. **Backup host configuration is host-managed.** Live scripts, systemd overrides, secrets, and some timers are not deployed from this repository. Reconcile them with configuration management and recheck live state before every recovery.
9. **RPO/RTO and ownership.** Service owner, recovery approver, communication contacts, RPO, and RTO still need formal approval.

## 12. Recurring recovery exercise

Recommended minimum exercise, subject to owner approval:

- Reconfirm backup timers and freshness markers.
- Select a recent snapshot and record its UTC timestamp.
- Restore at least one representative database from each engine into disposable isolated resources.
- Verify counts, indexes/constraints, and non-sensitive aggregates.
- Verify a sample encrypted object can be decrypted and compared.
- Exercise secret/key recovery from the independent escrow, not only from already configured host files.
- Record duration, failures, storage consumed, and cleanup evidence.
- Track open actions to closure. Repeat after major backup, encryption-key, schema, storage, or deployment changes.

Do not claim a recovery objective until the owner has approved it and a timed end-to-end exercise has demonstrated it.

## 13. Evidence and change history

- **2026-11-29 UTC:** Operator-provided logs show successful independent R2 access, snapshot `903394a2`, six PostgreSQL restores (456 tables), one MariaDB restore (61 tables), MongoDB restore (35 collections / 1,318 documents / zero failures), Redis restore (4 keys), and temporary-instance cleanup. Google Drive encrypted set: 151 files downloaded/decrypted, zero differences in the download-based check.
- **2026-11-30:** This runbook was added to the repository. It records database-level recovery as verified while explicitly keeping full application failover, R2 object recovery, secret escrow, RPO/RTO, and DNS/TLS cutover as open work.
