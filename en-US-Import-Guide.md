# Import Guide

[Home](Home) · [简体中文](zh-CN-Import-Guide) · [User Guide](en-US-User-Guide)

## Roots and organization

Mount NAS or computer directories into the application and select absolute paths visible in its filesystem tree. If host /volume1/books is mounted at /libraries/books, use the latter in the app. Upload targets must be writable, authorized, and inside enabled roots.

| Mode | Book placement |
| --- | --- |
| FLAT | Each detected file or directory resource at any depth becomes a separate book. |
| VOLUMES | Files at the root become separate books. Each first-level folder becomes a book containing resources at any depth below it. |

Audiobooks are not a third mode. Ordinary audiobook directories form separate resources. CD, Disc, Disk, 碟, 盘 and numbered variants may act as transparent track directories; ordinary subdirectories are not absorbed by their parent.

For “Three Body/Chinese/Proofread/02.epub”, VOLUMES places the resource under “Three Body” and preserves intermediate folders for navigation; FLAT makes it a separate book. There is no media-version hierarchy and no automatic title-similarity merging.

In v1.0.2, Docker directory pickers browse mounted folders and identify mount locations. Web library creation and editing share the same form; new libraries show expanded scan rules with a 10 KB minimum file size. Import settings no longer include the duplicate file management tab.

## Import steps

1. Add a library root and choose its organization mode.
2. Use Continue Import to discover files, identify resources, and process tasks. Initial discovery and later completion share this entry point.
3. Inspect import activity and allow subsequent metadata processing to update titles, authors, resource names, and covers.
4. Check format, permissions, and filters for failed items, then retry or rescan through the existing interface.

Browser uploads target a valid root and follow its layout, extension, and ignore rules. Renaming an extension does not convert a file.

## Originals and rescanning

Scanning and reading preserve originals without persisting derived EPUBs, ZIPs, or unpacked publications. Automatic scans retain historical nodes not found in that pass. Manual scans remove missing entries only after successful traversal. Symbolic links are recorded but not followed. Moving or renaming a file does not automatically migrate its identity.

Roots with existing source nodes cannot change organization mode in place. Try representative samples before bulk import. Check whether a deletion includes original files and retain backups.

See the [repository layout specification](https://github.com/GMD170629/ermao-library/blob/develop/docs/library-root-layout.md).
