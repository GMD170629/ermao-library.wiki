# User Guide

[Home](Home) · [简体中文](zh-CN-User-Guide) · [Supported formats](en-US-Supported-Formats)

## Setup and connection

After deploying the server, create an administrator and add library roots through setup. On Android, enter a server address reachable from the phone and sign in. The phone's localhost does not refer to your NAS or computer. Stable and Beta have separate application data and require separate sign-ins.

## Import and organization

Libraries have two organization modes: flat and volumes. Audiobooks are detected as resources, not a third organization mode. Directory locations determine books and resources; metadata supplements their display without automatically merging or moving files by similar titles. See the [Import Guide](en-US-Import-Guide).

Browse with search, filters, shelves, and book details. Import discovers and identifies resources before metadata processing; titles, authors, resource titles, and covers may update later. Missing covers do not prevent a valid import.

## Reading and progress

Open a resource from book details or resume from home. Ebooks, PDFs, comics, and audiobooks use their corresponding readers and players. Reflowable books first download and validate the complete original, then open it with a local parser. Initial opening therefore takes download time. No converted EPUB or unpacked publication is persisted in the library.

Chapters, fonts, themes, and paged or continuous modes depend on format and client. Progress belongs to each resource and synchronizes across first-party clients using the same server and account. Active readers offer a choice to jump to a newer remote position. A first-time delayed offline save can become the latest server position; synchronization does not simply take the largest percentage. Completion marks are independent of position, and removing a completion mark does not erase position.

Android displays positive reading progress below 1% as “<1%” and retains the continue-reading action. Book management includes tag editing, accessible from content browsing and book details.

## Audiobooks

Controls include playback, pause, chapters, tracks, speed, seeking, and sleep timers. File and directory resources have independent progress. The server preserves the original encoding; successful import does not guarantee decoding on every device.

## Downloads and Kindle

Open downloads from book or resource management to inspect tasks, failures, and retries. Book-level Kindle sending lets you select one EPUB/PDF attachment at a time and checks the 50 MB limit before sending. Configure SMTP and the recipient first, and approve the sender in Kindle settings. Queue success does not confirm receipt on the reading device.

## Deletion and administration

Book and resource deletion presents one confirmation after preparation, without asking you to type a name. Check whether the operation includes original-file deletion. The management interface shows execution, results, and retry options.

Settings include users, permissions, profiles, avatars, OPDS, backups, and logs, subject to your permissions.

## OPDS and PWA

OPDS 1.2 offers browsing, search, and original downloads using application account authentication, without third-party progress synchronization. Compatible browsers can install the web app as a PWA; installation does not imply a fully offline library.
