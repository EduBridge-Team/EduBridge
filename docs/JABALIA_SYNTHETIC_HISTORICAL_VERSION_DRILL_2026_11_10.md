# Synthetic encrypted historical-version recovery drill

**Scope:** The operator runs this exclusively as the non-root `backup` account (the recovery VM was renamed from `edubridge-backup` on 2026-12-10). The procedure tests **rclone copy --backup-dir** with one fictional nonempty attachment in a completely new Google Drive `synthetic-recovery-drills/<UTC-random-ID>/` folder, never the real `data/` or root `versions/` trees. A separate real 32-object legacy encrypted set was downloaded and decrypted successfully on 2026-12-14 (see evidence below); retention duration and logical application restoration remain unverified.

## Evidence before this drill

- The host-managed Google Drive service's referenced Bash script was found and inspected read-only. It contains `rclone copy`, `--backup-dir`, a `versions/` reference and UTC timestamp formatting, and no directly visible retention-age flags or `rclone sync/delete/purge` commands. This is code evidence, not proof that the historical version was recovered in production.
- Google Drive root `versions/` directory was not visible during the operator's prior read-only check. That may be expected if no original file was replaced. No historic retention duration has been approved.
- Separate real Jabalia offsite PostgreSQL restore and synthetic nonempty-file crypt recovery have passed. The institution has not signed off.

## Procedure and safeguards

The source script `scripts/jabalia-synthetic-version-retention-drill.sh`:

1. Refuses all hosts except `backup`, root execution and missing RAM scratch / rclone remotes. The production names `yalla-server` and `primary`, plus the retired recovery name `edubridge-backup`, are rejected.
2. Creates only fictional bytes tagged `ORIGINAL-A` and encrypts them via an ephemeral crypt backing directory using the **existing** rclone crypt remote (no config changes). Uploads ciphertext to its new unique Google Drive `current/` path.
3. Rewrites only the fictional local fixture as `UPDATED-B`, encrypts to a *separate* ephemeral directory and runs `rclone copy --backup-dir <drill>/versions/<UTC> --ignore-times` **against its own new isolated `current/` directory only**.
4. Independently downloads the historical A ciphertext and current B ciphertext from their respective synthetic folders. Verifies byte equality of each encrypted original to its downloaded counterpart using `rclone check --download`.
5. Decrypts only the independently downloaded ciphertexts and verifies the exact expected single-file inventory and distinct byte-for-byte original A vs updated B contents. Deletes ephemeral RAM scratch and retains the encrypted synthetic Google Drive prefix for operator-reviewed cleanup.
6. Never reads real DB dumps or teacher/admission attachments, never runs `sync`, `delete`, `purge`, changes systemd service config, or enables sensitive production uploads.

From an existing verified repository checkout, run:

```bash
bash -n scripts/jabalia-synthetic-version-retention-drill.sh
bash scripts/jabalia-synthetic-version-retention-drill.sh --execute
```

If GitHub SSH access is unavailable on the backup VM, use the **pinned merge SHA** HTTPS raw source of this script; download and validate it first before executing. Never pipe a remote URL directly to `bash`.

## Executed evidence — 2026-12-13 23:15 UTC

**Status:** PASS — operator-provided terminal output from the non-root `ubuntu` account on `backup`.

- The script was fetched from pinned EduBridge `main` commit `967d695a92f740f1f54d5aa2cf506c26211c5085`; the downloaded Git blob SHA-1 matched `b22e544bdd600ce4daea358210dd75db44f486ec`.
- Host/user guard passed (`backup`, `ubuntu`); both required remotes were present; `bash -n` passed.
- **Drill ID:** `20261213T231515Z-50d4e9a1e14ccbce`.
- Initial synthetic encrypted A uploaded: PASS.
- Updated synthetic encrypted B uploaded with isolated `--backup-dir`: PASS.
- Both ciphertext versions matched independent downloads: PASS.
- Original A and current B were independently decrypted and matched their exact distinct expected contents: PASS.
- Final result: `PASS: isolated encrypted Google Drive historical-version recovery`; shell result `0`.
- The unique encrypted synthetic prefix was intentionally retained for reviewed cleanup.

**Isolation:** The script used only `synthetic-recovery-drills/<Drill ID>/`. It did not write to the real `data/` or root `versions/` prefixes, and did not read real database dumps or teacher/admission attachments. The temporary RAM scratch directory was removed by the script.

**Limits:** This proves the configured Google Drive backend can preserve and recover an overwritten **synthetic encrypted object** using `--backup-dir`. It does not prove that real historical production objects exist or can be restored, any retention duration or lifecycle guarantee, independent GPG/crypt key escrow, a coherent Jabalia database + private-file recovery, application authorization, measured RPO/RTO, or institutional sign-off. Keep issues #1389 and #1364 open.

## Real historical legacy-set recovery — 2026-12-14

**Status:** PASS — operator-provided terminal output from non-root `ubuntu@backup`. This is separate from the synthetic A/B drill above.

- Four opaque encrypted-name directory prefixes outside Google Drive `data/` were inventoried as 32 objects / **4,177,720 encrypted bytes**, matching the dated 2026-10-11/12 initial-copy sample by exact count and total size.
- Prefix inventory was confirmed individually: 1 object / 58 bytes; 2 / 140 bytes; 26 / 3,655,922 bytes; and 3 / 521,600 bytes.
- All 32 ciphertext objects were downloaded into private `/dev/shm` scratch. The local encrypted inventory remained 32 objects / 4,177,720 bytes.
- Each of the four remote prefixes passed `rclone check --download` against its local downloaded copy. `CIPHERTEXT_INTEGRITY=PASS`.
- The existing `backupcrypt` crypt configuration decrypted the downloaded set successfully. The operator's non-content-revealing validation reported **32 decrypted files / 4,175,384 plaintext bytes** and manifest SHA-256 `9236eeb3ac9348f44728bbb1d633b8f81e209b5ee0aaeb90fc92f830d4812c4c`.
- `HISTORICAL_DECRYPTION=PASS`, `HISTORICAL_RECOVERY=PASS`, `SCRATCH_CLEANUP=PASS`, and `RESULT=0`.

**Safety:** This was a read-only retrieval from the four legacy Google Drive prefixes plus local decryption in RAM scratch. No Google Drive object was changed, and the real `data/` and root `versions/` prefixes were not written. Temporary plaintext and ciphertext scratch were removed. Filenames and contents were not printed or sent to GitHub.

**Evidence boundary:** This verifies that the 32-object legacy encrypted set can be downloaded, byte-checked against Google Drive, and decrypted with the currently configured `backupcrypt` key. It does not establish the semantic content/type of those files, a logical PostgreSQL/application restore, a coordinated database + teacher/admission private-file restore, provider retention duration/lifecycle, independent GPG/crypt key escrow, RPO/RTO, or institutional sign-off. Do not infer that root `versions/` is populated; it remains empty in the recorded inventory.

## Real historical legacy-set recovery — 2026-12-14 18:04 UTC

**Status:** PASS — operator-provided terminal evidence from non-root `ubuntu@backup`.

- Four opaque encrypted-name prefixes outside `data/` contained **32 objects / 4,177,720 encrypted bytes**. Their count and byte total match the dated 2026-10-11/12 initial-copy sample.
- All 32 objects were downloaded to private `/dev/shm` scratch. Each of the four prefixes passed `rclone check --download` against its local ciphertext copy.
- The existing `backupcrypt` configuration decrypted the set successfully: **32 files / 4,175,384 plaintext bytes**.
- Non-content-revealing manifest SHA-256: `9236eeb3ac9348f44728bbb1d633b8f81e209b5ee0aaeb90fc92f830d4812c4c`.
- `HISTORICAL_DECRYPTION=PASS`, `HISTORICAL_RECOVERY=PASS`, `SCRATCH_CLEANUP=PASS`, `RESULT=0`.

**Safety:** Read-only retrieval from the four legacy prefixes and local decryption in RAM scratch only. No Google Drive object was changed; real `data/` and root `versions/` were not written. Temporary ciphertext and plaintext scratch were removed. Filenames and contents were not printed or sent to GitHub.

**Evidence boundary:** This verifies download, ciphertext integrity and decryption of the 32-object legacy set using the currently configured `backupcrypt` key. It does not establish the semantic file types, a logical PostgreSQL/application restore, coordinated database + teacher/admission private-file recovery, provider retention duration/lifecycle, independent GPG/crypt key escrow, RPO/RTO, or institutional sign-off. Root `versions/` remains empty in the recorded inventory.

## Expected acceptance

Expected final message: `PASS: isolated encrypted Google Drive historical-version recovery`. Record the unique Drill ID, all redacted PASS/BLOCKER messages and UTC observed time in [Issue #1389](https://github.com/EduBridge-Team/EduBridge/issues/1389). The remote synthetic folder remains for later narrowly authorized cleanup. Never run a recursive deletion on the real backup `data/` or `versions/` prefixes.

**Limit:** A passing result proves only that a **synthetic** overwritten encrypted object was preserved and later independently recovered via the configured Google Drive backend. It does not prove older real snapshots exist, duration of retention, lifecycle controls, key escrow recovery, approved RPO/RTO, real synchronized DB+private backup application recovery, or signed institution acceptance. Keep #1389 and #1364 open.
