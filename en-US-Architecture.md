# Architecture

[Home](Home) · [简体中文](zh-CN-Architecture) · [Development](en-US-Development)

The unified server exposes Web and API through one public port. A Python worker processes imports and background tasks. SQLite stores application records, originals remain in configured library roots, and application data must persist under STORAGE_ROOT.

The web app uses Next.js; the backend uses Python 3.11, FastAPI, and SQLAlchemy. Native clients share business logic and contracts in KMP, while Android Compose and iOS SwiftUI own their interfaces and platform SDK adapters. Native readers do not embed the Web Reader.

Data identity follows LibrarySourceNode → LibraryBook → LibraryReadableResource → LibraryResourceAsset. Source nodes record paths, books aggregate independently readable file or directory resources, and assets represent actual files. Progress belongs to resourceId and media access uses assetId. The old Work → MediaVersion → Volume hierarchy no longer applies.

First-party progress uses Reader v5. Engines supply complete Locators separately from displayed percentages; server and shared contracts own authorization and saving semantics. Reflowable readers integrate Readium and parse complete originals locally. PDF, comics, and audio have platform adapters. A versioned machine contract generates reader safety rules.

See the [code structure](https://github.com/GMD170629/ermao-library/blob/develop/docs/business-code-layering-and-refactoring.md), [Reader architecture](https://github.com/GMD170629/ermao-library/blob/develop/docs/mobile-reader-architecture.md), and their accepted ADRs for current ownership and implementation details.
