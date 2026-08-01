# Supported Formats

[Home](Home) · [简体中文](zh-CN-Supported-Formats) · [User Guide](en-US-User-Guide)

| Media type | Formats | Processing |
| --- | --- | --- |
| Ebooks | EPUB, MOBI, AZW, AZW3, PRC, FB2, TXT | Imported and read directly |
| Ebook documents | PDF | Imported and read directly as e-book media |
| Comics | CBZ, ZIP image archives | Read as ordered image pages |
| Audiobooks | M4B, M4A, MP3 | Audio and chapter/track metadata are imported |

## DRM

DRM-protected Kindle and other protected files are not supported. The project does not remove or bypass DRM.

## Media versions and volumes

- A work has at most one e-book, one comic, and one audiobook media version.
- Each independent file is a volume; split-track audiobook directories form volumes as described in the import guide.
- Volume numbers are optional and repeatable labels. Explicit library order controls display and continue reading.
- Format, publisher, language, ISBN, narrator, cover, and reading progress belong to a volume.
- EPUB, PDF, and other format volumes may coexist in one e-book media version without sharing progress.

## Automatic conversion

Every format in the table is directly readable. Automatic conversion is an optional derived-resource workflow handled by the persistent Python worker:

- MOBI, AZW, AZW3, and PRC require `mobitool`;
- FB2 and TXT use the built-in converter;
- generated EPUB files are validated and published as separate derived volumes;
- source and derived EPUB volumes are linked by provenance and retain independent files, fingerprints, and progress.

Configuration:

```dotenv
EBOOK_CONVERSION_ENABLED=true
LIBMOBI_BIN=mobitool
EBOOK_CONVERSION_TIMEOUT_SECONDS=600
```

The production image contains the required libmobi tools. Install them separately for local development.

## Comic recommendations

- Use browser-readable PNG, JPEG, or WebP images inside ZIP/CBZ.
- Use consistently zero-padded names such as `001.jpg`, `002.jpg`.
- Avoid unnecessary nested directories, system files, and damaged images.
- Very large images or archives increase extraction and initial load time.

## Audiobook recommendations

- Keep multi-track books in one work directory with ordered filenames.
- Embedded M4B chapters generally provide the best chapter experience.
- Consistent title, author, album, and track numbers improve identification.
- Actual codec playback depends on the client browser and operating system.

## Recognition failures

Make sure the extension matches the real file content. Renaming an extension does not convert a file. Check the import task details and system logs for the exact failure.
