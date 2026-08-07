# Architecture

[Home](Home) · [简体中文](zh-CN-Architecture) · [Development](en-US-Development)

Production uses one unified image with one public web port.

```mermaid
flowchart LR
    Client["Browser / PWA"] -->|HTTP 3000| Web["Next.js Web"]
    Web -->|/api/*| API["FastAPI API<br/>127.0.0.1:8000"]
    API --> DB["SQLite"]
    API --> Storage["Application storage<br/>/app/storage"]
    Worker["Python Import Worker"] --> DB
    Worker --> Libraries["Original files<br/>any mounted directory"]
    Worker --> Storage
    Web --> Libraries
```

## Components

### Next.js Web

- Next.js 16, React 19, TypeScript, and Tailwind CSS
- Desktop, mobile, and PWA interfaces
- Library, detail, settings, reader, and player views
- Proxies `/api/*` to FastAPI inside the container

### FastAPI API

- Python, FastAPI, and SQLAlchemy
- Accounts, library data, settings, backups, health, OPDS, and media APIs
- Initializes and upgrades the SQLite schema at startup
- Listens on `127.0.0.1:8000` inside the unified container

### Python worker

- Processes persistent import and watch queues
- Uses Watchdog to observe configured folders
- Extracts metadata, covers, chapters, audio data, and comic pages
- Uses libmobi, EbookLib, lxml, Mutagen, and related components
- Optionally converts supported text ebooks into separate derived EPUB volumes
- Processes metadata lookup, sidecar OPF/cover writeback, and recoverable queues asynchronously

### SQLite

SQLite is the only currently supported database:

```text
STORAGE_ROOT/database/shuku.sqlite3
```

It stores accounts, works, media versions, volume resources, import tasks, per-volume progress, and settings. Original reading files are not stored in the database.

The library aggregate is `LibraryWork → LibraryMediaVersion → LibraryVolume → LibraryFile`. `LibraryMediaVersion` only represents `EBOOK / COMIC / AUDIOBOOK`, with `(workId, mediaKind)` enforcing at most one version of each medium per work. Format, publication details, narrator, cover, statistics, progress, and bookmarks are scoped to `volumeId`.

## File boundaries

- `/monitor`: the default Compose library-mount example, not a fixed root
- Other mounted directories: any existing, readable absolute path exposed in the filesystem tree may be a watched folder; upload destinations must also be writable and remain inside an enabled watched folder
- `/app/storage`: database, session keys, cache, logs, and derived files
- source files remain after conversion and import
- directory backups must cover `/app/storage` and every configured library mount

## Readers and players

- EPUB: official EPUB.js npm dependency plus the application's adapter layer
- MOBI, AZW, AZW3, PRC, FB2, and TXT: directly readable through the Foliate adapter
- PDF: PDF.js
- Comics: project-owned comic reader adapter
- Audiobooks: HTML5 Audio and application playback state

Reader preferences are managed through the volume reader. EPUB supports paged or scrolled flow, comics support paged or vertical continuous flow, and PDF is fixed to paged mode in v0.5.1.

EPUB.js is treated as an immutable third-party dependency. Reader behavior is implemented through its public APIs in project-owned controller, presentation, and input code.

The public reader contract uses the volume-scoped v3 endpoints: `/api/reader/v3/volumes/{volumeId}/bootstrap`, `progress`, and `bookmarks`. Media files use `/api/volumes/{volumeId}/file`. Reader v2 and legacy Edition resource endpoints return HTTP 410 only; no second business implementation is maintained.

## Internationalization

The Web app supports `zh-CN` and `en-US`. Shared messages live under `apps/web/i18n`; dates, numbers, and dynamic content follow the active locale.

## Runtime and health

The unified startup launches:

```text
uvicorn app.main:app
python -m app.worker.main
node apps/web/server.js
```

Health endpoints:

```text
/api/health
/api/system/health
```

Only the Web port needs to be published. The API and worker cooperate inside the unified container.
