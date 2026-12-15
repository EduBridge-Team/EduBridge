# Offsite encrypted backup operations (Oracle, R2, Google Drive)

**Operational snapshot: 2026-10-12.** This documents the running backup VM configuration verified interactively; the backup VM's scripts, systemd overrides, secrets and schedules are **host-managed**, not deployed from this repository. Verify the live host before changes. Use UTC throughout.

**Current host identity update (2026-12-12):** The recovery VM's OS hostname is `backup`, renamed from `edubridge-backup` on 2026-12-10. Historical observations below retain the hostname used at their recorded dates. Use `backup` for current interactive commands. Existing `edubridge-backup-*` systemd unit and timer names remain unchanged; they are service identifiers, not the OS hostname.

## Scope and topology

- Production Oracle host: `yalla-server`; current backup Oracle VM hostname: `backup` (formerly `edubridge-backup`). Their 10.0.0.0/16 VCN ranges overlap and are **not** evidence of working private network connectivity. A restricted, read-only SSH forced command is used to retrieve Jabalia database archives.
- Main and Jabalia run separate PostgreSQL 17 instances. A PostgreSQL dump **does not** contain R2 media.
- Restricted R2 remote `r2source:` provides read-only access to **four** buckets: `edubridge-media`, `edubridge-private`, `edubridge-jabalia-media`, and `edubridge-jabalia-private`. The main database backup is also uploaded separately to private R2 by the production backup process.
- `backupcrypt:` is an rclone crypt remote backed by `/srv/edubridge-backups/encrypted` on the backup VM. The R2 mirror and Jabalia dump are stored there encrypted, including timestamped old versions.
- `gdrive-offsite:` is a separate Google Drive remote. It copies **the raw encrypted local directory**, not plaintext or decrypted `backupcrypt:` content, to `EduBridge-Encrypted-Offsite-Backups/data`. Changed objects go to the sibling `versions/<UTC timestamp>` directory via `--backup-dir`. The earlier 32-object encrypted legacy set remains under four opaque directory prefixes outside `data/`; it was downloaded, ciphertext-verified and decrypted successfully on 2026-12-14 (see dated evidence below). Use `rclone copy`, **never `sync`**.
- Google Drive is a third copy in a different provider account, **not a substitute for encrypted recovery-key escrow**.

## Live tasks, schedules and validation

| Task on `backup` (unit names retained) | Systemd timer | Scheduled UTC | Success marker |
| --- | --- | --- | --- |
| Encrypted R2 mirror | `edubridge-r2-backup.timer` | Around 03:00 daily | `/home/ubuntu/backup-scripts/last-success` |
| Jabalia encrypted PostgreSQL archive pull | `edubridge-jabalia-db-pull.timer` | Around 04:30 daily | `/home/ubuntu/backup-scripts/last-success-jabalia` |
| Raw encrypted offsite copy + download verification | `edubridge-gdrive-offsite.timer` | 05:30 UTC daily, up to 10 min random delay | `/home/ubuntu/backup-scripts/last-success-gdrive` |
| Freshness and disk monitoring | `edubridge-backup-health.timer` | Approximately hourly | Healthchecks.io success ping after successful health service |

The production Jabalia database archive is generated around **04:00 UTC** by `jabalia-backup.timer` on the production host; this is a different service from the pull timer on the backup VM. Service/timer names and exact scheduling must be validated against the host, not assumed from this document.

On `backup` (formerly `edubridge-backup`), run read-only diagnostics:

```bash
systemctl list-timers --all edubridge-r2-backup.timer edubridge-jabalia-db-pull.timer edubridge-gdrive-offsite.timer edubridge-backup-health.timer --no-pager --full
systemctl --failed --no-pager
for unit in edubridge-r2-backup.service edubridge-jabalia-db-pull.service edubridge-gdrive-offsite.service edubridge-backup-health.service; do
  printf '%s\n' "$unit"
  systemctl show "$unit" -p Result -p ExecMainStatus --no-pager
done
sudo journalctl -u edubridge-backup-health.service -n 30 --no-pager
```

Health script `/home/ubuntu/backup-scripts/check-backup-health.sh` checks the age of **all three separate success markers** (30-hour threshold) and invokes `check-storage.sh` (currently configured to alarm at 80% disk utilization). It fails with a nonzero exit status for stale/missing markers or unhealthy storage. `OnFailure` hooks call the existing Telegram alert service; failure alerts were tested via the standalone alert service.

The health systemd service also has an `ExecStartPost` drop-in that invokes `/home/ubuntu/backup-scripts/healthchecks-ping.sh`. A successful run sends a Healthchecks.io success ping; an unsuccessful health check does **not** send a success ping. Healthchecks.io independently monitors check `EduBridge Backup Server` (period 1 hour, grace 20 minutes) and sends **Telegram** notifications (email can remain as a redundant destination). This can alert when the entire backup server stops or loses network access. Keep the private ping URL in `/home/ubuntu/backup-scripts/secrets/healthchecks.url` mode 600. Do not paste it in logs, issues, or PRs.

**Operational caveat:** A successful health-marker check proves only recent script success, not source completeness, recoverability or an application's successful recovery. The outbound success ping depends on Healthchecks.io reachability; if the external endpoint rejects requests, `ExecStartPost` can make the service fail, which is intentional visibility but should be distinguished from a failed backup.

## Non-destructive verification

```bash
# On backup; reads only.
rclone listremotes
rclone size gdrive-offsite:EduBridge-Encrypted-Offsite-Backups/data
rclone check /srv/edubridge-backups/encrypted \
  gdrive-offsite:EduBridge-Encrypted-Offsite-Backups/data \
  --download --one-way --transfers 1 --checkers 2
/home/ubuntu/backup-scripts/check-backup-health.sh
```

`--download` checks actual remote encrypted bytes rather than only timestamps. `--one-way` tolerates extra historical objects at the target; it does **not** prove an older version is recoverable. No deletions, renames, or restoration into production are part of these commands. Avoid running verification concurrently with an active copy when possible.

**Observed 2026-10-11/12:** Initial Google Drive copy had **32 matching encrypted objects**, total **3.984 MiB (4,177,720 bytes)**, **zero differences** using `rclone check --download --one-way`. A second copy into `data/` passed with the same 32 matching objects; the Google Drive systemd service and its health marker succeeded. Jabalia pull passed source-vs-destination SHA-256 comparison. A 48-hour simulated stale Google Drive marker correctly produced a critical failure. Telegram failure delivery and external Healthchecks.io DOWN notification were each tested using non-production test signals. Counts and sizes are a **dated sample**, not a recurring inventory or retention guarantee.

## Live Google Drive verification and synthetic historical-version drill — 2026-12-13

Operator-provided read-only checks on `backup` (`ubuntu`) reported the following:

- Source `/srv/edubridge-backups/encrypted` and Google Drive `data/` each contained **180 objects / 54.708 MiB** at the inventory check.
- `rclone check` with `--download --one-way --transfers 1 --checkers 2` completed with exit 0: **180 matching files, 0 differences, 0 missing on Drive, and 0 read errors**.
- A `rclone copy --dry-run` against the real `data/` destination checked 180/180 objects, reported 0 B transferred and exit 0. The real `data/` inventory was unchanged. The real root `versions/` prefix remained absent in the before/after read-only probes; the dry-run did not create its proposed timestamped path.
- `rclone backend features gdrive-offsite:` on the installed Ubuntu package reported `Move=true`, `Copy=true`, `DirMove=true`, and MD5 support. Installed package: `1.60.1+dfsg-3ubuntu0.24.04.6`; no package upgrade was performed.
- The operator then executed the pinned synthetic drill from EduBridge `main` commit `967d695a92f740f1f54d5aa2cf506c26211c5085` (Git blob SHA-1 `b22e544bdd600ce4daea358210dd75db44f486ec`). Drill ID: `20261213T231515Z-50d4e9a1e14ccbce`. Initial A upload, isolated B overwrite using `--backup-dir`, independent ciphertext downloads/checks, and exact separate decrypt/content checks all passed; shell result `0`.
- The encrypted synthetic prefix remains on Google Drive for reviewed cleanup. No real `data/` or root `versions/` objects were modified by the drill.

**Interpretation:** The configured Google Drive backend and installed rclone binary passed a functional synthetic `--backup-dir` historical-version preservation/recovery test. The absent real root `versions/` prefix is consistent with the current dry-run finding no files to copy or replace; it is not evidence that real historical versions exist or were recovered.

**Still unverified:** availability/recovery of real historical production objects; any provider lifecycle or retention duration; independent GPG/crypt key escrow; full coordinated real Jabalia database + teacher/admission private-file offsite recovery; application authorization; RPO/RTO; and institutional sign-off. Keep issues #1389 and #1364 open. No Rclone upgrade, real backup overwrite, `sync`, delete, purge, or retention operation was performed.

## Google Drive inventory and legacy pre-`data/` copy review — 2026-12-14

Operator-provided read-only evidence from `backup` (`ubuntu`):

- Local encrypted source and Google Drive `data/` each contained **182 objects / 58,299,712 bytes**. A full two-way `rclone check --download` completed with exit 0: **182 matching, 0 different, 0 source-only, 0 Drive-only, 0 errors**.
- Recursive Drive inventory: **220 files / 62,478,058 bytes** total: `data/` 182 files / 58,299,712 bytes; root `versions/` 0 files; `synthetic-recovery-drills/` 6 files / 626 bytes; and four encrypted-name directory prefixes outside `data/` containing **32 files / 4,177,720 bytes**.
- The 32-object count and exact byte total match the dated 2026-10-11/12 initial-copy sample. On 2026-12-14, all 32 objects (4,177,720 encrypted bytes) were downloaded, each prefix passed `rclone check --download`, and the existing `backupcrypt` configuration decrypted 32 files (4,175,384 plaintext bytes). Manifest SHA-256: `9236eeb3ac9348f44728bbb1d633b8f81e209b5ee0aaeb90fc92f830d4812c4c`; RAM scratch cleanup passed.
- Read-only checks reported Drive quota 15 GiB total, 59.584 MiB used, 14.877 GiB free, and Trash 0 B. Recursive `--drive-trashed-only` inventory returned zero files.
- Rclone config inspection showed `use_trash` at its default (`true`) and `keep_revision_forever` at its default (`false`). These are client defaults, not proof of a provider-wide retention/lifecycle policy.
- Root crontab search found zero matching cleanup/backup lines. The ubuntu crontab was unavailable to the non-root check. The checked systemd timer list showed no explicit Google Drive cleanup timer; this does not rule out Google Workspace/Vault policy or provider-side lifecycle settings.
- A read-only comparison of each legacy prefix against the **current** local source returned exit 1 because the remote objects were absent from that current source path. This does not show corruption and is not a valid historical-content comparison against a newer source tree.

**Next gate:** all 18 PostgreSQL custom-format archives passed `pg_restore --list` and full reads to `/dev/null` with PostgreSQL 17.11. Perform a read-only capacity/isolation preflight first. Any disposable logical PostgreSQL restore requires separate explicit approval for the isolated target, resource limits and cleanup plan. Do not write to real `data/` or root `versions/`.

**Still unverified:** logical PostgreSQL restore and application validation; provider lifecycle/retention duration; independent GPG/crypt key escrow; coordinated Jabalia database + teacher/admission private-file offsite recovery; application authorization; RPO/RTO; and institutional sign-off. Root `versions/` remained empty in the recorded inventory. Keep issues #1389 and #1364 open.

## Real historical legacy-set recovery — 2026-12-14

Operator-provided output from non-root `ubuntu@backup`:

- Four opaque encrypted-name prefixes outside `data/` contained 32 objects / 4,177,720 encrypted bytes, matching the dated 2026-10-11/12 initial-copy sample by count and size.
- All 32 objects were downloaded to private `/dev/shm` scratch. Each prefix passed `rclone check --download` against its downloaded ciphertext.
- The existing `backupcrypt` configuration decrypted the set: 32 files / 4,175,384 plaintext bytes.
- Non-content-revealing manifest SHA-256: `9236eeb3ac9348f44728bbb1d633b8f81e209b5ee0aaeb90fc92f830d4812c4c`.
- `HISTORICAL_DECRYPTION=PASS`, `HISTORICAL_RECOVERY=PASS`, `SCRATCH_CLEANUP=PASS`, `RESULT=0`.

No remote object was changed. Real `data/` and root `versions/` were not written. Temporary ciphertext and plaintext scratch were removed; names and contents were not disclosed.

**Limit:** Files were decrypted and hashed but not semantically classified or used in a logical database/application restore. Retention duration, independent key escrow, coordinated Jabalia DB + teacher/admission private-file recovery, application authorization, RPO/RTO and institutional sign-off remain open. Root `versions/` remains empty in the recorded inventory.

### Metadata-only MIME classification — 2026-12-14

Operator-provided output from a second isolated RAM-scratch retrieval/decryption run:

| Detected MIME type | Files | Plaintext bytes |
|---|---:|---:|
| `application/octet-stream` | 18 | 3,552,526 |
| `image/jpeg` | 3 | 140,385 |
| `image/png` | 5 | 482,287 |
| `text/plain` | 6 | 186 |
| **Total** | **32** | **4,175,384** |

- Totals reconcile exactly with the prior decrypted inventory. `CLASSIFICATION=PASS`, `SCRATCH_CLEANUP=PASS`, `RESULT=0`.
- This was MIME-type metadata only. `application/octet-stream` remains a generic/undetermined classification for 18 files; the output does not identify their semantic formats or contents.
- No filenames or file contents were printed. The recovered files were not used in a database/application restore, and no remote object was modified.

**Next classification gate:** all 18 generic files have now been identified by signature as PostgreSQL custom database dump archives. Inspect them with `pg_restore --list` and full archive reads to `/dev/null`, without printing names or contents. Any logical database restore requires separate explicit approval.

### PostgreSQL archive signature classification — 2026-12-14

Operator-provided output from an isolated RAM-scratch re-download/decryption and file-signature scan:

- All **18** files previously reported as `application/octet-stream` have the `PostgreSQL custom database dump - v1.16-0` signature.
- `GENERIC_FILES=18`, `SIGNATURE_CLASSIFICATION=PASS`, `SCRATCH_CLEANUP=PASS`, `RESULT=0`.
- Together with the previous MIME inventory, the 32-file legacy set contains 18 PostgreSQL custom-format dump archives, 3 JPEG files, 5 PNG files and 6 `text/plain` files.
- This identifies the archive format signature only. It does not establish archive readability, database identity, dump completeness, successful `pg_restore`, or logical/application recovery.

**Next gate:** on `backup`, use the installed PostgreSQL client in a no-database, read-only archive inspection: `pg_restore --list` for all 18 dumps and a full archive-to-`/dev/null` read to test decompression. Summarize only counts and version metadata; do not print database names, table/object names, SQL, or data. A logical restore into a disposable isolated PostgreSQL instance requires a separate explicit approval.

### PostgreSQL custom-archive readability validation — 2026-12-14

Operator-provided read-only archive inspection on `backup`: PostgreSQL client `pg_restore 17.11 (Ubuntu 17.11-1.pgdg24.04+2)`.

- All **18/18** files with the PostgreSQL custom archive signature passed `pg_restore --list`.
- All **18/18** archives passed a full `pg_restore --exit-on-error --file=/dev/null` read; no database connection or SQL execution occurred.
- TOC entry counts ranged from **359 to 665**; 18 archives were found, 18 passed, 0 failed.
- `POSTGRES_ARCHIVE_VALIDATION=PASS`, `SCRATCH_CLEANUP=PASS`, `RESULT=0`.

**Evidence boundary:** This proves the archives can be indexed and fully read by the PostgreSQL 17.11 client. It does not prove database identity, logical restore success, extension availability, schema/data consistency, application compatibility, or coordinated media/private-file recovery.

**Next gate:** first perform a read-only capacity and isolation preflight on `backup`. A disposable PostgreSQL 17 logical restore is a separate write operation and must not be started until the operator explicitly approves the proposed isolated target, resource limits, and cleanup plan. Never restore into an existing or production database.

## Key custody and secrets

- Never commit `rclone.conf`, `*.env`, OAuth tokens, crypt passwords, SSH private keys, GPG passwords, Telegram bot credentials or Healthchecks ping URLs.
- Active `rclone` config is `/home/ubuntu/.config/rclone/rclone.conf` on the backup VM (mode 600), with `r2source:`, `backupcrypt:` and `gdrive-offsite:`.
- An AES-256 GPG-encrypted export `/home/ubuntu/backup-scripts/recovery/rclone-recovery-20261012.conf.gpg` was SHA-256 checked against the source config and separately stored outside Oracle. Its **GPG passphrase** must be kept independently; crypt remote passwords must also be recoverable by authorized operators.
- Rotate credentials after suspected exposure; preserve least-privilege R2 read-only access and never print decrypted config in a ticket or terminal transcript.

## Recovery runbook and limits

1. Declare incident and identify affected stack (main vs Jabalia), last good UTC snapshot, requested RPO/RTO, and authorized recovery operator.
2. On an **isolated** machine, recover the encrypted `rclone` config using independently stored GPG passphrase. Restore needed `rclone crypt` credentials without disclosing them; ensure access to the source backups.
3. Retrieve encrypted objects from Google Drive **to a fresh scratch directory**, without pointing at the production host. Recreate the expected crypt backing layout under a dedicated directory; configure a temporary crypt remote for that new path. For original files from the timestamped Drive `versions/` tree, reconstruct their relative paths appropriately in a fresh scratch area, never in-place.
4. List candidate database backups; decrypt and verify the expected PostgreSQL 17 dump. Restore with PG17 into a **disposable isolated database**, with no production network or mounts; validate schema counts, integrity and selected application-level invariants **without exposing student records**. Inspect R2 media/private objects separately and confirm permissions.
5. Document evidence, approvals, and recovery time, then only perform production cutover through a reviewed incident plan. Do not run destructive commands against production (`docker compose down -v`, `migrate:fresh`, or an in-place `pg_restore`).

A previous isolated PostgreSQL 17 restore of an encrypted Jabalia dump succeeded (66 tables); a separate main PostgreSQL 17 restore was also previously exercised. **A complete from-Google-Drive disaster recovery including decrypt, media restore, application login, and permission checks has not yet been demonstrated.** Perform that drill periodically. Google Drive quota, storage costs, retention, deleted-object handling, and restoration RPO/RTO must be reviewed explicitly.

Related: [disaster recovery](DISASTER_RECOVERY.md), [storage and media](STORAGE_AND_MEDIA.md), [incident response](INCIDENT_RESPONSE.md).
