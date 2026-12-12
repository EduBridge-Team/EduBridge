# Database and R2 disaster recovery

Reviewed 2026-11-30. Recovery drills must use isolated resources only. This page is the concise evidence summary; follow the detailed [Disaster Recovery Runbook](DISASTER_RECOVERY_RUNBOOK.md) for incident preparation, safe restore procedures, application recovery, cutover, rollback, and open actions.

**Current host identity update (2026-12-12):** The independent recovery VM's OS hostname is `backup`, renamed from `edubridge-backup` on 2026-12-10. The dated recovery evidence below retains the historical hostname in use when each drill was performed.

## Latest independent recovery evidence — 2026-11-29

The independent recovery VM (`edubridge-backup`) opened the primary Restic repository on Cloudflare R2 using a separate read-only credential and separately stored Restic password. Snapshot `903394a2` (2026-11-29 20:09:16 UTC, tag `oracle-primary`) was used for the recorded tests.

Successful isolated restores on the recovery VM:

| Engine | Database / service | Verified result |
| --- | --- | ---: |
| PostgreSQL 17 | Masari | 9 tables; 76 rows |
| PostgreSQL 17 | Schools Main | 102 tables |
| PostgreSQL 17 | Schools Jabalia | 104 tables |
| PostgreSQL 17 | EduBridge | 102 tables |
| PostgreSQL 17 | Jabalia | 104 tables |
| PostgreSQL 17 | ChessCoach | 35 tables; 235 rows |
| MariaDB 11.4.14 | Souq Qareeb | 61 tables; 7.50 MB reported |
| MongoDB 8.0.38 / Tools 100.18.0 | Yalla | 35 collections; 1,318 documents; 0 failures |
| Redis 7.4.12 | ChessCoach RDB produced by 7.4.11 | 4 keys; checksum valid |

The six PostgreSQL restores total **456 tables**. Including the 61 MariaDB tables, **517 relational tables** were restored. MongoDB and Redis were verified separately by collection/document and key counts.

The temporary database instances and scratch directories were stopped and removed after the tests. These are database-level restore results, not proof of full application failover.

### Encrypted file recovery evidence

- WordPress `wp-content` archive extracted and enumerated: 11,165 files.
- Yalla uploads archive extracted and enumerated: 49 files.
- The dated Google Drive encrypted set contained 151 files (41.806 MiB reported by rclone). All 151 were downloaded and decrypted in a temporary recovery directory; download-based comparison reported zero differences and 151 matching files.

This does **not** prove that every current R2 media/private object was restored into a new bucket or that application authorization works against restored objects.

## Earlier recovery evidence

- Main local PostgreSQL 17 dump: SHA256/readability and isolated restore successful (65 tables).
- Jabalia local PostgreSQL 17 dump: SHA256/readability and isolated restore successful (65 tables).
- Main private-R2 dump `edubridge-20261009T173102Z.dump`: downloaded from R2, matched its recorded SHA256, restored to isolated PG17 with exit code 0, 65 tables, 0 unvalidated constraints. Temporary objects were cleaned.
- The encrypted Jabalia offsite dump was restored into a disposable PostgreSQL 17 cluster on the backup VM with exit code 0 (66 tables).
- The encrypted R2 four-bucket mirror and Google Drive offsite copy were verified on 2026-10-11/12. That dated 32-file verification is historical evidence, not a current inventory guarantee.

## Safe diagnostics

Check main and Jabalia services separately with their respective systemd timers and journal logs. On the backup VM, inspect the live timer and service state before relying on this documentation. Host-managed scripts, credentials, systemd overrides, and schedules may change independently of this repository.

Use `deploy/verify-backup-archive.sh` only with actual existing dump paths and matching checksum files; never guess archive names.

## Restore drill requirements

Use PostgreSQL 17 tools for PG17 archives. Create a disposable isolated database/cluster with no production mounts, no production network, and a suitably sized temporary filesystem. Restore with `pg_restore --no-owner --no-acl --exit-on-error`; use a new database and validate table counts, representative aggregates, indexes, and constraints without displaying private records.

For MariaDB, MongoDB, and Redis, use isolated temporary data directories and private sockets or loopback-only listeners. Validate archive integrity and non-sensitive aggregate counts. Stop the exact temporary process before deleting its data directory.

Never restore into production databases or volumes; never run `docker compose down -v` or `migrate:fresh` for a recovery drill.

## Emergency recovery

Assign an incident owner and recovery approver; preserve logs, snapshots, checksums, and secrets; determine the required recovery point and data-loss window; restore to isolated resources; validate tenant separation and application functions; authorize any production cutover separately.

Follow the [Disaster Recovery Runbook](DISASTER_RECOVERY_RUNBOOK.md) and [Incident Response](INCIDENT_RESPONSE.md).

## Outstanding production-readiness items

- Full application stack rebuild and application-level recovery on the recovery VM have not been demonstrated.
- Complete restore of main/Jabalia R2 media/private objects into isolated recovery buckets, including authorization checks, remains outstanding.
- Full independent recovery of all application secrets and encryption-key escrow has not been demonstrated.
- RPO/RTO, retention objectives, recovery ownership, and approval contacts require formal sign-off.
- A DNS/TLS/Cloudflare cutover, user login, write-freeze/reconciliation, and failback drill have not been performed.
- The project backup script's local cleanup was temporarily changed from deletion to printing old candidates on 2026-11-29. Review disk usage and approve a tested retention policy before re-enabling deletion.
- The Masari Restic retention check was a dry-run; no snapshots were deleted. This is not proof of a global R2 lifecycle policy.
- `unified-monitoring-agent_restarter.service` appeared in a failed-unit listing during the 2026-11-29 investigation; its current state was not reverified in the recovery drill.

A successful database restore is not an application-level recovery or privacy audit. Do not describe the recovery VM as a production-ready hot standby until the outstanding application, object, secrets, cutover, and failback exercises have passed.

See [Offsite backup operations](OFFSITE_BACKUP_OPERATIONS.md), [Storage and media](STORAGE_AND_MEDIA.md), and [Architecture](ARCHITECTURE.md).
