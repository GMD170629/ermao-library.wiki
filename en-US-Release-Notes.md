# Release Notes

[Home](Home) · [简体中文](zh-CN-Release-Notes) · [GitHub Releases](https://github.com/GMD170629/ermao-library/releases)

This page records the synchronization boundary between the Wiki and the project. The Wiki now reflects commits and releases after 2026-08-01 18:47 through **v0.5.1 (2026-08-07)**.

> The entries below are historical summaries from each release, not current feature documentation. Use the topic pages in this Wiki and the current application UI for present behavior, configuration, and navigation.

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
