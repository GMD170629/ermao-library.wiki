# Backup and Recovery

[Home](Home) · [简体中文](zh-CN-Backup-and-Recovery) · [Installation](en-US-Installation)

Ermao Books separates application data from original reading files. A reliable backup must cover both.

## Data locations

| Data | Default location | Purpose |
| --- | --- | --- |
| SQLite database | `STORAGE_ROOT/database/shuku.sqlite3` | Accounts, library records, progress, and settings |
| Application storage | Host `STORAGE_PATH` | Database, derived files, cache, logs, and session keys |
| Original reading files | Default `MONITOR_HOST_PATH` plus every additional library mount in Compose | Source ebooks, PDFs, comics, and audiobooks |

## In-application backup

Database backups can be created and restored from Settings. `POST /api/backups` can also create a backup archive.

The current application backup format is v3 and includes media versions, volume resources, per-volume progress, and bookmarks. The new application does not convert or directly restore old-schema v2 application backups. Restore preflight returns `BACKUP_REVISION_UNSUPPORTED` before clearing any existing data. Restore an old backup with the old application first, then upgrade the application and database.

An application backup includes database data and system settings, but excludes:

- original reading files;
- reader content files;
- cover image files;
- host-level `compose.yaml` and `.env`.

An application backup is therefore not a replacement for a directory-level backup.

## Recommended strategy

Keep all of the following:

1. An application-generated database backup archive.
2. The complete `STORAGE_PATH`.
3. The complete `MONITOR_HOST_PATH` and every other configured host library directory.
4. `compose.yaml` and a securely stored `.env`.

Apply the `3-2-1` principle where possible: three copies, two media types, and one off-site or offline copy.

## Consistent directory backup

The safest procedure is:

```bash
docker compose stop web
# Copy STORAGE_PATH and every library mount with snapshots, rsync, or another backup tool.
docker compose start web
```

An atomic storage snapshot is also suitable after writes are briefly stopped. Avoid copying only a busy SQLite file and assuming it is necessarily consistent.

## Restore

1. Stop the container.
2. Preserve the current damaged or replaced data for rollback.
3. Restore the complete `STORAGE_PATH`.
4. Restore `MONITOR_HOST_PATH` and every other library directory at its previous container mount target.
5. Correct UID/GID ownership and permissions.
6. Start the container.
7. Verify health, sign-in, work counts, progress, and file access.

```bash
docker compose up -d
docker compose logs --tail=100 web
curl http://127.0.0.1:3000/api/health
```

## Database upgrades and rollback

When an existing Alembic database is behind head, the application creates a raw SQLite snapshot before running migrations. The media-version/volume change is a coordinated database, API, Web, and Mobile upgrade; mixed old and new services are not supported. To roll back, stop the new release, restore the pre-migration snapshot, and start the old release. Never connect old code to the contracted new schema.

## Common post-restore issues

- **Cannot sign in:** make sure the database and session keys came from the same backup set.
- **Works exist but files fail to open:** confirm every source directory is restored at the absolute container path stored by the database. That path may be `/monitor`, `/libraries/books`, or another location.
- **Permission errors:** align `PUID`/`PGID` with restored directory ownership.
- **Covers are temporarily missing:** caches may need to be regenerated.
- **Duplicate imports:** do not immediately rescan an unverified duplicate directory tree.

Always preserve the current data before recovery. Do not overwrite the only database copy.
