# Release Notes

[Home](Home) · [简体中文](zh-CN-Release-Notes)

Documentation is synchronized with v1.1.0 (2026-09-16). [Stable release](https://github.com/GMD170629/ermao-library/releases/tag/v1.1.0).

## v1.1.0

### Features and improvements

- Download and install application updates from the About page. Administrators can prepare an update without stopping services, then separately confirm installation and an application service restart.
- Update checks, download progress, verification, installation results and errors now share one status bar. New versions appear in orange; once the package is downloaded and verified, Update now becomes available. Refreshing the page restores the update status.
- Installation confirmation explains that queue processing will pause, running tasks must finish and services will be temporarily unavailable. Cancelling does not install anything. After a connection loss, the app checks the installation outcome instead of submitting it again.
- Compatible deployments reuse unchanged dependencies and download only dependency packages that need to change. Updates verify packages and the runtime environment before installation, then back up the database after application activity stops.

### Upgrade notes

- If your current version has no in-app update action, first upgrade through your existing Docker or fnOS deployment method while retaining your data and library mounts. In-app updates require a supported deployment and a compatible runtime environment.
- Installation temporarily interrupts service. Do not stop the container or device. If the environment is incompatible or installation fails, follow the deployment and log guidance rather than clearing the database.

## v1.0.4

### Fixes and improvements

- Improve image-directory and audiobook-directory imports by reducing repeated work across large collections of pages or tracks. Adding or changing files reuses import results for unchanged files.
- Fix library and directory Continue import actions failing to recover after temporary read errors or process interruptions when files have not changed. Valid saved results are reused, and one failed file does not force every successful file to be processed again.
- Improve scanning of added, moved, and deleted files, as well as changes to directory metadata and covers. Incomplete directory reads preserve existing content instead of treating temporary access failures as deletions.
- Fix smart-shelf filtering and rule editing.

### Upgrade notes

- Pending legacy import tasks are migrated automatically while preserving libraries, resources, valid assets, and reading progress. Libraries do not need to be rebuilt. When the previously processed file version cannot be established, the next import of that resource may conservatively process its files once more.

## v1.0.3

- Image directories and PDFs without valid metadata artwork now use their first page as the cover. This applies automatically to new imports; existing resources can use Regenerate cover. Manually protected covers are preserved.
- Fix original-file storage in the Web reader over plain HTTP. Reading starts after the download completes and passes integrity checks.
- Cached originals reopen without another download. Upgrading clears the old reading cache, so files need to download again on first use.

## v1.0.2

- Improve concurrent SQLite writes by separating lock waits from SQL execution budgets. Retry import completion writes without repeating completed import work.
- Browse mounted folders in Docker deployments and identify mount locations in library and destination directory pickers.
- Refine Android content browsing and book tag editing, and preserve the launcher's original colors. Reading progress below 1% now displays as “<1%” and correctly retains the continue-reading state.
- Improve system bar backgrounds and icon appearance in the Android full-screen audio player.
- Refine Web library creation and editing forms, Chinese and English layouts, scan switches, and metadata provider settings. Remove the duplicate file management entry from import settings.
- Deliver the Android APK, fnOS FPK, SHA-256 files, and amd64/arm64 Docker image together. Android retains its stable signing identity for data-preserving upgrades. An iPhone arm64 Release IPA for iOS 1.0.2 (build 3), requiring iOS 17 or later, and its SHA-256 checksum are also provided. Users must sign the IPA themselves before installation; it cannot be installed directly. This supplementary package fixes only two Swift references to Kotlin-exported enum names, with no business logic changes; the original v1.0.2 tag is unchanged. Physical-device installation and runtime acceptance of this supplementary package have not yet been completed.

## v1.0.1

- Fix the release pipeline that failed to produce the v1.0.0 fnOS package. Android APK, fnOS FPK, and the amd64/arm64 Docker image now share one stable release workflow.
- Verify APK and FPK completeness and SHA-256 checksums before publication. Incomplete uploads cannot publish the Release or promote stable image tags.
- Fix backend cover dependency wiring and batch creation of import tasks while preserving empty values for missing covers and the separate book identification step.
- Update Android to 1.0.1 with the existing stable signing identity, allowing a data-preserving upgrade from v1.0.0. The iOS source version is synchronized; this release does not include an IPA.

## v1.0.0

Ermao Library v1.0.0 improves native reading, library imports, progress synchronization, and everyday management. The web app, server, Android app, iOS app, and shared reader packages use version 1.0.0.

- **Reading and listening**: native clients provide ebook, PDF, comic, and audiobook entry points. Improvements cover TXT chapter and font-size position restoration, comic reading-direction changes, audio rotation, and chapter transitions. Readers retain originals without persisting converted EPUBs or unpacked copies.
- **Cross-device progress**: first-party clients share position-saving and synchronization semantics, with improved resume information on home, detail, and player views. Active readers offer an explicit jump when a newer remote position is found. Completion status is stored separately from reading position.
- **Libraries and metadata**: real directories determine books and readable resources, with flat and volume organization modes. Staged imports and metadata identification improve book titles, authors, volume titles, and missing-cover handling.
- **Downloads and Kindle**: mobile download and Kindle lists share consistent management feedback. Book-level sending lets users select eligible resources, with EPUB/PDF attachment validation and a 50 MB limit before sending.
- **Everyday management**: deleting a book or volume requires one confirmation without typing its name. User management, OPDS settings, avatars, logs, and bilingual operation feedback are improved.

### Installation and limitations

The stable Android package is `com.ermao.library`, version `1.0.0` (versionCode `1`). The independent beta channel uses `com.ermao.library.beta` and requires a separate sign-in. Obtain the APK from this Release's assets and verify it against the matching SHA-256 file.

The v1.0 acceptance scope covers fresh installations, without a promise of direct upgrades from 0.x databases or clients. Back up old data and use a separate application data directory. Deploy the matching backend before the new clients, especially the volume source-file deletion endpoint. OPDS provides browsing, search, and original downloads without third-party progress synchronization. Audiobooks are not transcoded; decoding depends on the client. Synchronizing the iOS version does not mean an IPA is included in this delivery.

On September 13, 2026, the project owner confirmed acceptance was complete and approved the stable release. Earlier incomplete candidate acceptance records are obsolete and have been removed from the current documentation.

## v0.5.1

- Redesigned reader controls and mobile layouts, with expanded EPUB, comic, and PDF typography, width, paging, and display preferences. Preferences are now managed inside the reader.
- Improved comic continuous reading, page caching, wake lock, and progress restoration. PDF continuous scrolling is temporarily disabled; PDF uses paged mode in this release.
- Added explicit work merging and improved mobile batch actions, volume-cover selection, and legacy path compatibility.
- Metadata changes can be written asynchronously to sidecar OPF files and separate covers. Queue recovery and file-change observation are stronger, while source book files remain unchanged.
- Added indexes for reading progress, library queries, and system events to improve large-library performance and recovery.

## v0.5.0

- Added an OPDS 1.2 catalog for compatible readers to browse works and volumes and acquire files.
- Added volume management on work details and import support for CBR/RAR comic archives and many more audiobook formats.
- Unified metadata lookup and file-writeback workflows, with automatic rate limiting for external providers.
- Improved Foliate caching, reading-entry recovery, import grouping, and volume ordering.

## v0.4.7

- Improved multi-volume recognition, grouping, and ordering across ebooks, comics, PDFs, text, and audiobooks.
- Work details now expose each volume's source paths for easier verification.
- Fixed undersized fixed-layout EPUB pages when viewport metadata is missing or invalid.

## v0.4.6

- Introduced one volume-resource model for ebooks, comics, PDFs, text, and audiobooks.
- Reader v3 and the Foliate runtime support EPUB, MOBI, AZW3, FB2, TXT, and other reflowable formats with stronger chapters, progress, bookmarks, themes, and paging.
- Improved metadata and cover extraction for PDFs, audio, and reflowable books, including numeric-only volume recognition.
- Added staged, recoverable legacy database migration and schema normalization.

Full per-version notes are available in the repository's [`release-notes`](https://github.com/GMD170629/ermao-library/tree/main/release-notes) directory and on GitHub Releases.
