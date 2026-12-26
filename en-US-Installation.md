# Installation and updates

[Home](Home) · [简体中文](zh-CN-Installation)

Open the assets in [Releases](https://github.com/GMD170629/ermao-library/releases). Choose `.fpk` for fnOS or `.apk` for Android. Some releases only update the server. For a standalone container, see [Docker quick start](en-US-Quick-Start).

## Install on fnOS

1. Install the FPK manually in App Center. Choose an available port. The default is `3000`.
2. In fnOS, open **App Settings → Accessible Files**. Add one or more regular folders. Grant read access for existing books and write access where you plan to upload.
3. Save and **restart Ermao Books**. Open the desktop shortcut and create the administrator account.
4. In **Add Library**, select the authorized folder. A NAS folder at `/vol2/1000/media/books` appears as `/libraries/vol2/1000/media/books`.

Without folder access the site still opens, but the folder list is empty. Save and restart after changing folders or permissions.

## Move from the old fnOS share

> **Copy your books before upgrading.** If you used `/shuku.library`, copy the originals to a regular folder. Compare counts and open a few copies. [Back up application data](en-US-Backup-and-Recovery) separately.

Choose **Update** when installing the new FPK. The installer leaves books in place and keeps the old `/libraries/books` records unchanged. Grant access, restart and select the new path. If a populated library has a locked path, add a new library and check books and progress before making changes to old records.

A fresh install clears application data without making a backup. Moving from 0.x to 1.x requires a fresh install. Plan for loss of accounts and progress before proceeding.

## Update a running server

**Before upgrading to v1.8.1**, [restore any old backup](en-US-Backup-and-Recovery) you need through the web interface. The new fnOS package listens on IPv4 only for direct connections. If you use IPv6 directly, check access over IPv4 or through the fnOS gateway first.

Back up first and read the target release notes. Pause uploads, reading and playback during the restart.

- **Web updates** — Open **Settings → About** and check for updates. If a download is offered, wait for it to finish, select **Update now** and confirm. Keep the server powered on.
- **Docker image** — When the release requires an image update, run `docker compose pull web` followed by `docker compose up -d web` in the original deployment folder. Keep the same mounts.
- **fnOS package** — Update the FPK in App Center to get folder permissions. A web update alone leaves the fnOS mounts unchanged.
- **Android** — Install the new APK from the same channel over the existing app. The server and phone update separately.

After restart, verify the running version in **Settings → About** and resume a book you recognize.
