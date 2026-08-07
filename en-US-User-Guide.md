# User Guide

[Home](Home) · [简体中文](zh-CN-User-Guide) · [Supported Formats](en-US-Supported-Formats)

## First-time setup

When an empty database is opened, the setup wizard asks you to:

1. Create the initial administrator.
2. Add one or more watched folders.
3. Confirm the basic library settings.

There is no default account. Use a unique, sufficiently long administrator password.

## Import reading files

Reading files can be uploaded from a browser or imported automatically from watched NAS/server directories. The standalone [Import Guide](en-US-Import-Guide) covers:

- complete upload and file-import procedures;
- watched-folder and file-manager configuration;
- every import preference;
- naming conventions for ebooks/documents, comics, and audiobooks;
- failures, incorrect grouping, deletion, and re-import.

EPUB, MOBI, AZW, AZW3, PRC, FB2, TXT, PDF, CBZ/ZIP, CBR/RAR, and supported audio formats are directly readable. A text ebook may also be converted into a separate derived EPUB volume; the source volume remains available with independent progress.

## Organize the library

- Search and filter by title, author, media type, format, tag, series, and reading status.
- Group items on custom shelves.
- View dynamic unread, reading, and completed states derived from volume progress.
- Edit titles, authors, covers, tags, series, and volume information.
- Enrich metadata through Smart Organization.
- Review duplicate files, cross-media works, and consecutive or repeated-number volumes.
- In **All Books**, select at least two works, preview their volumes and metadata, and merge them into one new work. Volumes, progress, shelf relationships, and unresolved organization jobs are preserved.

Metadata integrations can include supported Douban, Bangumi, and AI providers. Availability and terms are controlled by those external services.

## Read ebooks, PDFs, and comics

The work detail page has fixed Ebook, Comic, and Audiobook media tabs, with at most one media version of each kind. Select a volume within a tab to open `/reader/{volumeId}`. Depending on the volume format, readers provide:

- table-of-contents or chapter navigation;
- keyboard, button, tap-zone, or touch navigation;
- progress positioning;
- font, theme, and display settings;
- format-appropriate EPUB, PDF, or comic modes.
- in-reader EPUB typography, weight, spacing, paragraphs, margins, width, spread, and paged/scrolled controls; comic single/double-page, direction, fit, width, gap, and continuous-reading controls.

Progress and bookmarks are stored independently for every volume and synchronized across devices using the same server. Library cards show the continue-volume title and that volume's progress, not a work-wide percentage. A work is complete only when every visible, authorized volume is at 100%; adding a volume recalculates completion immediately. Browser privacy restrictions, offline state, or account changes can delay synchronization.

PDF currently uses paged reading; continuous scrolling is temporarily disabled in v0.5.1. Reader preferences are adjusted directly in the reader controls, and the separate **This Device** settings page has been removed.

## Access through OPDS

An administrator can enable the OPDS 1.2 service under **Settings → OPDS** and confirm the public URL. Copy the generated catalog URL into a compatible OPDS reader, then sign in with an Ermao Books account using HTTP Basic authentication. Disabling the service immediately stops all OPDS access.

OPDS exposes works and volumes and supports file acquisition, but format, cover, progress, and authentication behavior varies by third-party client. Ermao Books cross-device progress synchronization remains a Web/PWA reader capability.

## Metadata sidecars

Under **Settings → Smart Organization**, configure local metadata-source priority and optionally write later metadata changes asynchronously to sidecar OPF files and separate covers. Source EPUB, PDF, comic, and audio files are not modified. Disabling the feature stops new tasks; already queued tasks continue.

## Listen to audiobooks

The audio player supports:

- single-file, multi-track, and multi-volume books;
- a volume dropdown on the work page and in the mini player;
- chapter navigation;
- play/pause, seeking, forward, and rewind;
- speed and volume controls;
- a sleep timer;
- a cross-page mini player and listening progress.

Each volume of a multi-volume audiobook has its own tracks, chapters, and progress. The dropdown shows the current volume and opens an equal-width, scrollable list whose scrollbar is hidden. Reopening the audiobook restores the most recently played volume when possible, otherwise the first volume is selected.

At the end of a volume, the player saves that volume as complete and stops instead of automatically starting the next volume. The app does not calculate a duration-weighted whole-book percentage; the audiobook is complete only after every visible, authorized volume is complete.

## Send to Kindle

1. Open **Settings → Email and Kindle**.
2. Configure the SMTP server.
3. Enter the Kindle recipient address.
4. Approve the sender in the Amazon/Kindle account.
5. Select the target EPUB or PDF volume on a work page, send it, and review delivery history.

For failures, check SMTP credentials, TLS mode, sender verification, attachment limits, and the Kindle approved-sender list.

## Data and accounts

The settings center covers profiles, passwords, user permissions, database backup and recovery, system health, and logs. Exact administrator capabilities depend on the installed application version.

For a forgotten password, the server creates a local `reset-password.html` file. It is written to the watched library root when available, otherwise to the `password-reset` directory under application storage. The token expires after 30 minutes and can be used only once.

## PWA

Supported browsers can install the app as a PWA:

- Android/desktop Chrome: use **Install app**.
- iOS/iPadOS Safari: **Share → Add to Home Screen**.

The application shell may be cached, but library data, synchronization, and media operations still require access to the server.
