# Supported Formats

[Home](Home) · [简体中文](zh-CN-Supported-Formats) · [User Guide](en-US-User-Guide)

| Media type | Formats | Processing |
| --- | --- | --- |
| Ebooks | EPUB, MOBI, AZW, AZW3, PRC, FB2, TXT | Imported unchanged and opened with the reflowable reader |
| Ebook documents | PDF | Imported and read directly as e-book media |
| Comics | CBZ, ZIP, CBR, RAR image archives | Read as ordered image pages |
| Audiobooks (common) | M4B, M4A, M4R, MP3, MP2, AAC, FLAC, WAV, RF64, W64, OGG, OGA, OPUS, WEBA | Original encoding is retained; chapter/track metadata is imported |
| Audiobooks (compatible import) | AC3, E-AC-3, AIFF, AMR, APE, CAF, DTS, DSD, MKA, WMA, WavPack, and others | Importable when recognized by ffprobe; playback depends on the browser |

## DRM

DRM-protected Kindle and other protected files are not supported. The project does not remove or bypass DRM.

## Media versions and volumes

- A work has at most one e-book, one comic, and one audiobook media version.
- Each independent file is a volume; split-track audiobook directories form volumes as described in the import guide.
- Volume numbers are optional and repeatable labels. Explicit library order controls display and continue reading.
- Format, publisher, language, ISBN, narrator, cover, and reading progress belong to a volume.
- EPUB, PDF, and other format volumes may coexist in one e-book media version without sharing progress.

## No format conversion

Import keeps each file in its original format. It does not automatically convert MOBI, AZW, AZW3, PRC, FB2, or TXT into EPUB, and it does not create a derived EPUB volume for those files. The reader opens supported source formats directly. Renaming a file extension does not change or convert the content.

## Comic recommendations

- Use browser-readable PNG, JPEG, or WebP images inside ZIP/CBZ or RAR/CBR.
- Use consistently zero-padded names such as `001.jpg`, `002.jpg`.
- Avoid unnecessary nested directories, system files, and damaged images.
- Very large images or archives increase extraction and initial load time.

## Audiobook recommendations

- Keep multi-track books in one work directory with ordered filenames.
- Embedded M4B chapters generally provide the best chapter experience.
- Consistent title, author, album, and track numbers improve identification.
- Actual codec playback depends on the client browser and operating system.
- The server does not transcode audiobooks; successful import does not guarantee decoding on every device.
- General video containers and DRM audio containers are not imported as audiobooks.

## Recognition failures

Make sure the extension matches the real file content. Check **Settings → Library Sources and Import → Import History** and **Settings → System Logs** for the exact failure.
