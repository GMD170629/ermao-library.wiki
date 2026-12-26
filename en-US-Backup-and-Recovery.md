# Backup and recovery

[Home](Home) · [简体中文](zh-CN-Backup-and-Recovery)

When moving disks, it’s easy to leave reading history behind. Your originals and your reading records live in separate places. Take both.

| Keep | Docker quick start | fnOS package |
| --- | --- | --- |
| Accounts, settings, progress and covers | Entire `data/storage` folder | `storage` in the persistent app directory, `TRIM_PKGVAR/storage` |
| Books, tracks, images and OPF files | `library` and every additional mount | All authorized book folders and any originals still in the old share |
| Deployment details | `compose.yaml`, `.env` and running version | Version, port, folder paths and permissions |

## Make a portable backup

1. Record the running version from **About**. Note the volume and position of a book you’ve read so you can check it later.
2. Wait for uploads and imports to finish. Pause reading and playback. Run `docker compose stop web` in the deployment folder or stop the app in fnOS App Center.
3. Copy everything in the table to another disk or device. Preserve paths and permissions. A database file alone is incomplete.
4. Check the copies and run `docker compose start web` or start the app in App Center. Restrict access to backups because they contain private data and keys.

## Restore on the same server or a new one

Stop the service and keep a separate copy of the current data. Restore the complete folders and configuration using the version recorded above. Check that each library path seen by the app still matches. On fnOS, pay attention to volume numbers after a disk change.

Start the service, sign in, compare library counts and open the volume you noted earlier. Check your reading position. If a folder looks empty, verify mounts and permissions before scanning. For a rollback, restore the data saved before the upgrade.

> **Before upgrading to v1.8.1**, restore any backup you need through the old web interface. Existing backup files are kept, but the web backup and restore controls are removed.

## What the v1.8.0 web backup includes

Open **Account & Settings → Data & System → Backup and Restore** and choose **Backup**. It saves records such as metadata, tags, progress, configuration and cover indexes. **Original books and cover images are excluded.** The backup stays in the server’s data folder.

Restoring overwrites related records and requires compatible backup and database schema versions. Save current data first, then select or upload a backup and confirm.
