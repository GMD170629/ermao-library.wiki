# User Guide

[Home](Home) · [简体中文](zh-CN-User-Guide) · [Supported Formats](en-US-Supported-Formats)

## First-time setup

When an empty database is opened, the setup wizard asks you to:

1. Create the initial administrator.
2. Add one or more watched folders.
3. Confirm the basic library settings.

There is no default account. Use a unique, sufficiently long administrator password.

## Import reading files

### Upload

Upload a supported ebook, PDF, comic, or audiobook from **All Books**. The selected destination must stay within `MONITOR_ROOT`.

### Watched folders

Add `/monitor` or a subdirectory under **Settings → Library Sources and Import**. The worker discovers and imports new files placed in the corresponding host directory.

### Import tasks

The import task view provides:

- queued, processing, completed, and failed states;
- parsing and conversion progress;
- failure details;
- search, filtering, retry, rescan, and bulk cleanup actions.

Text-based ebooks may be converted to EPUB before becoming readable. The source file is retained.

## Organize the library

- Search and filter by title, author, media type, format, tag, series, and reading status.
- Group items on custom shelves.
- Manage statuses such as unread, reading, and completed.
- Edit titles, authors, covers, tags, series, and volume information.
- Enrich metadata through Smart Organization.
- Review duplicates, alternate editions, and consecutive volumes.

Metadata integrations can include supported Douban, Bangumi, and AI providers. Availability and terms are controlled by those external services.

## Read ebooks, PDFs, and comics

Select an edition from the work detail page. Depending on format, readers provide:

- table-of-contents or chapter navigation;
- keyboard, button, tap-zone, or touch navigation;
- progress positioning;
- font, theme, and display settings;
- format-appropriate EPUB, PDF, or comic modes.

Reading progress is saved and synchronized across devices using the same server. Browser privacy restrictions, offline state, or account changes can delay synchronization.

## Listen to audiobooks

The audio player supports:

- single-file and multi-track books;
- chapter navigation;
- play/pause, seeking, forward, and rewind;
- speed and volume controls;
- a sleep timer;
- a cross-page mini player and listening progress.

## Send to Kindle

1. Open **Settings → Email and Kindle**.
2. Configure the SMTP server.
3. Enter the Kindle recipient address.
4. Approve the sender in the Amazon/Kindle account.
5. Send an EPUB or PDF from a work page and review delivery history.

For failures, check SMTP credentials, TLS mode, sender verification, attachment limits, and the Kindle approved-sender list.

## Data and accounts

The settings center covers profiles, passwords, user permissions, database backup and recovery, system health, and logs. Exact administrator capabilities depend on the installed application version.

For a forgotten password, the server creates a local `reset-password.html` file. It is written to the watched library root when available, otherwise to the `password-reset` directory under application storage. The token expires after 30 minutes and can be used only once.

## PWA

Supported browsers can install the app as a PWA:

- Android/desktop Chrome: use **Install app**.
- iOS/iPadOS Safari: **Share → Add to Home Screen**.

The application shell may be cached, but library data, synchronization, and media operations still require access to the server.
