# Backup and Recovery

[Home](Home) · [简体中文](zh-CN-Backup-and-Recovery)

## What to back up

| Content | Location in the Quick Start example |
| --- | --- |
| Accounts, settings, progress, and other app data | The entire `data/storage` folder |
| Original ebooks, comics, PDFs, and audiobooks | `library` and every additional book folder |
| Docker configuration | `compose.yaml` and `.env`, if present |

On fnOS, back up both the application's `storage` data folder and the `shuku.library` shared folder. App data is stored in the fnOS application's persistent-data location, separate from the shared library; confirm its location on your NAS.

Keep a copy on another disk or device, rather than only on the same drive.

## Create an in-app backup

On the web, open **Settings → Data & System → Backup and Restore**, create a backup, and confirm that it appears successfully in the list.

This saves records such as book information, account permissions, reading progress, bookmarks, and settings. **It does not include original books or cover image files**, so it cannot replace a full folder backup. Backup files are stored inside the app-data directory; a disk failure may also destroy backups on that disk.

## Make a full backup

1. Pause imports and reading, then stop Ermao Books. For Docker, run this in the original deployment folder:

   ```bash
   docker compose stop web
   ```

2. Copy all app data, original book folders, and deployment configuration to your backup location.
3. Start the app again:

   ```bash
   docker compose start web
   ```

On fnOS, stop and start the app through App Center. Do not copy just an individual database file while the app is running.

## Restore

**Keep a copy of your current data first. An in-app restore overwrites existing book information, progress, and related settings.**

- **Restore an in-app backup:** select it under **Backup and Restore** and follow the confirmation prompts. Original book files are neither restored nor deleted by this operation. If an old backup is unsupported, keep it and restore it in a matching older installation first; do not force repeated imports.
- **Restore complete folders:** stop the app, restore all app data, book folders, and deployment configuration, and use an app version matching the backup. Keep the same library paths used inside the app and check permissions before starting it.

Afterward, check sign-in, book counts, file opening, and reading progress. To return to an older version, restore its matching full backup from before the update; do not open newer data directly with an older app.
