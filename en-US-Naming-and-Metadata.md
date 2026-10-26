# Naming and Metadata

[Home](Home) · [Importing and Organizing](en-US-Import-Guide) · [Supported Formats](en-US-Supported-Formats) · [简体中文](zh-CN-Naming-and-Metadata)

To correct titles, authors, and covers, you can name files and folders consistently, add an OPF sidecar, edit information in the app, or apply results from an online search. This page explains what each method changes and which metadata files scanning actually reads.

- [Books, resources, and tracks](#books-resources-and-tracks)
- [Defining titles and authors](#defining-titles-and-authors)
- [Folder layouts](#folder-layouts-to-copy)
- [Metadata support by format](#what-scanning-reads-for-each-format)
- [App editing, online recognition, and OPF examples](#adding-and-correcting-information)
- [Source priority](#which-source-wins)
- [Applying changes and saving to files](#applying-changes-and-saving-to-files)
- [Troubleshooting](#why-information-is-missing-or-unchanged)

## Books, resources, and tracks

| Information belongs to | Purpose | Example |
| --- | --- | --- |
| Whole book or work | The library entry, with its title, author, description, tags, series, and cover | “Collected Stories,” by “Alex Smith” |
| Readable resource | An independently opened file, image folder, or audio folder, with its own title, volume number, description, publication information, and cover | “Collected Stories Vol.2,” a PDF, or one comic volume |
| Audio track | One audio segment; its title appears in the track list | “001 Opening,” rather than the whole book's title |

**Single books** creates a separate book for each recognized readable resource; an image or multi-track audio folder can itself be a resource. **Volumes** groups resources under their first-level folder; individual files at the library root still become separate books. **Folder structure determines grouping. Similar titles do not automatically merge books.**

A book with exactly one enabled resource can inherit that resource's local metadata candidates. A book with multiple resources does not arbitrarily take one volume's embedded title, author, or description as its own. For a multi-volume work, place `metadata.opf` in the work's folder or edit the whole book directly.

## Defining titles and authors

### Whole-book naming examples

These show what the **name source** supplies. Final values may differ when OPF or embedded metadata takes priority, or when a field has been edited manually.

| File or work-folder name | Whole-book title supplied by the name | Author supplied by the name |
| --- | --- | --- |
| `三体.epub` | 三体 | None |
| `三体 - 刘慈欣.epub` | 三体 | 刘慈欣 |
| `[三体][刘慈欣].epub` | 三体 | 刘慈欣 |
| `三体 作者：刘慈欣.epub` | 三体 | 刘慈欣 |
| `三体 [作者：刘慈欣]` (folder) | 三体 | 刘慈欣 |
| `三体 第二卷 - 刘慈欣.epub` | 三体; also supplies volume number 2 | 刘慈欣 |

An explicit author marker is recommended: `Book Author：Alex Smith.epub`. The parser accepts `作者：`, `作者:`, `Author:`, and `Author：`. The full-width colon in `Author：` can be used in a Windows filename; Windows does not allow an ASCII colon in filenames. A recognized file extension is removed before name parsing; folder names are not treated as file extensions.

Only the object's own name is parsed. For example, **Single books** does not infer the author of `Alex Smith/Book.epub` from its parent folder. With **Volumes**, that first-level `Alex Smith/` folder becomes a work entry, so an author folder is not a substitute for a work folder.

### Resource titles differ from whole-book titles

The resource name fallback preserves the complete volume name. It extracts an author portion only when there is an explicit author marker:

| Name | Whole-book name parsing | Resource name fallback |
| --- | --- | --- |
| `三体 - 刘慈欣.epub` | Title “三体,” author “刘慈欣” | Keeps “三体 - 刘慈欣” as the volume title; this separator does not extract a resource author |
| `三体 第二卷 作者：刘慈欣.epub` | Title “三体,” author “刘慈欣,” volume number 2 | Volume title “三体 第二卷,” author candidate “刘慈欣,” volume number 2 |

When valid OPF or embedded titles exist, the configured local source order still determines the resource title. In **Single books**, the book uses the publication's original title; embedded series metadata does not make every volume display only the same series name.

### Subtitles, editions, and series

Separators and brackets in a name may be treated as title/author boundaries. Do not put an edition label where an author is expected, such as `Book (Revised Edition)`, or assume `Title - Subtitle - Author` is unambiguous. Prefer:

```text
[Book：Revised Edition][Alex Smith].epub
Book-Subtitle Author：Alex Smith.epub
[Spider-Man][Stan Lee].cbz
```

The first example uses a full-width colon that can be used in Windows filenames. For exact titles, multiple authors, or special punctuation, OPF or app editing is clearer. In OPF, use one `dc:creator` element per author rather than relying on commas in a filename to define separate people.

| Field | Meaning | Example |
| --- | --- | --- |
| Title / volume title | The work's name or the currently readable file's name | Book “Collected Stories”; resource “Collected Stories Vol.2” |
| Series name | The series the work belongs to | Example Adventures |
| Series index | This work's position in the series | 2 |
| Volume number | The current resource's number, not the total number of volumes | 2 |

Suffixes such as `Vol.02` or `第二卷` can supply a volume number. A sorting prefix such as `001` does not necessarily become a series index. Series metadata does not move files or regroup them automatically.

## Folder layouts to copy

In each block, `library/` is the library root. Names illustrate the layout; the source order described below still determines displayed metadata.

### Single ebooks

```text
library/
  Novel Author：Alex Smith.epub
  Essays Author：Jamie Lee.pdf
  Travels Author：Sam Taylor.txt
```

Choose **Single books** for a separate book per file. Individual files at the root also remain separate books in **Volumes**.

### Multiple volumes and multiple formats

```text
library/
  Collected Stories Author：Alex Smith/
    metadata.opf
    Volume 1.epub
    Volume 1.opf
    Volume 2.epub
    Volume 2.opf
  Essays Author：Jamie Lee/
    metadata.opf
    Essays.epub
    Essays.pdf
```

With **Volumes**, this creates “Collected Stories” and “Essays” as two work entries; open either to select a volume or format. With **Single books**, every EPUB and PDF becomes a separate book. A shared folder does not merge multiple formats in that mode.

The work's `metadata.opf` describes the collection; `Volume 1.opf` and `Volume 2.opf` describe individual volumes. Both `Essays.epub` and `Essays.pdf` can use `Essays.opf` if it exists. That sidecar cannot be assumed to affect only the EPUB.

### Image comics and comic archives

```text
library/
  Comic A Author：Alex Smith/
    metadata.opf
    001.jpg
    002.jpg
    003.jpg
  Comic B Author：Jamie Lee/
    metadata.opf
    01.cbz
    01.opf
    02.cbz
    02.opf
```

“Comic A” is one image-folder resource. In **Volumes**, “Comic B” is one work with two resources; in **Single books**, its CBZ files become two books. Inside a CBZ/ZIP, number images `001.jpg`, `002.jpg`, and so on. If using `ComicInfo.xml`, place it at the archive root as shown in the example below.

### Single-file, multi-track, and multi-disc audiobooks

```text
library/
  Story A Author：Alex Smith.m4b
  Story A Author：Alex Smith.opf
  Story B Author：Jamie Lee/
    metadata.opf
    001 Opening.mp3
    002 Departure.mp3
  Story C Author：Sam Taylor/
    metadata.opf
    CD1/
      001.mp3
      002.mp3
    CD2/
      001.mp3
      002.mp3
```

Story A is a single-file resource; Story B's tracks form one folder resource. `CD1` and `CD2` are disc groups that can belong to the same audiobook; names such as `Disc1`, `Disk1`, `碟1`, and `盘1` are also supported. Ordinary subfolder names define separate resources. Do not put unrelated stories into one track folder and expect filenames to split them into books.

Consecutive, equally padded page and track numbers are convenient in file managers and other software; zero padding is not mandatory for import. Audio can also contain disc and track number tags, so keep those consistent with filenames.

## What scanning reads for each format

**Embedded metadata** lives inside the publication. A **sidecar** is a separate metadata file beside it. This table describes scanning and import; individual fields must actually exist and be readable.

| Format | Embedded information automatically read by scanning | Sidecar support | Main fields and limits |
| --- | --- | --- | --- |
| EPUB | OPF inside the EPUB | OPF | Title, authors, description, tags, language, publisher, publication date, identifier/ISBN, series/index, and cover references. The package OPF is located through EPUB container information, not an arbitrary XML placed beside it |
| FB2 | title-info, publish-info, document-info, and related elements in description | OPF | Title, authors, description, genre tags, language, publication information, identifier, and series/index; author information is not extracted from body text |
| MOBI / AZW / AZW3 / PRC | Readable publication metadata inside the file | OPF | Can supply title, authors, language, publication information, identifier/ISBN, description, tags, covers, and other available fields; availability varies by file. DRM is unsupported |
| TXT | Encoding and limited language detection; no title, author, or description extraction from the body | OPF | Supply title and author through names, OPF, or app editing. Writing “Author: Someone” at the start of the text does not populate the author field |
| PDF | Info dictionary and XMP | OPF | Title, authors, description, and keywords; XMP can also supply language, publisher, publication date, identifier/ISBN. No OCR or body-text search is used |
| CBZ / comic ZIP | `ComicInfo.xml` inside the archive | OPF | Title, Writer (Penciller if missing), Summary, Series, Publisher, and Tags (Genre if missing). Volume/Number are parsed, but not every parsed value is applied to displayed book fields |
| CBR / comic RAR | Current scanning does not extract archived `ComicInfo.xml` | OPF | Importable pages do not imply readable embedded metadata; use names or OPF for titles and authors |
| Image comic folder | Folder name; the first image in reading order can supply a cover when no valid metadata cover exists | Directory OPF | Scanning does not automatically read a `ComicInfo.xml` beside the images, or use image EXIF/IPTC as book information |
| Audio files / multi-track audiobooks | Supported audio tags, artwork, and chapters | File or directory OPF | Album, author, narrator, series/volume number, track titles, and other available fields. Format and tag-version support varies; unreadable or absent optional information remains unknown |

### PDF field mapping

| PDF information | Use in the app |
| --- | --- |
| Info `/Title`; XMP `dc:title` | Title |
| Info `/Author`; XMP `dc:creator` (or PDF Author) | Authors |
| Info `/Subject`; XMP `dc:description` | Description |
| Info `/Keywords`; XMP `dc:subject` | Tag candidates; do not assume every keyword string becomes separate tags |
| XMP `dc:language`, `dc:publisher`, `dc:date`, `dc:identifier` | Language, publisher, valid publication date, and identifier; an ISBN-marked identifier can supply ISBN |

Each valid XMP field takes priority over its Info counterpart; missing values fall back to Info. Blank titles and placeholders such as “Untitled” may be ignored.

### Audiobook tags

| Information to supply | Common readable tag keys |
| --- | --- |
| Album / work-title candidate for a single-file audiobook | `album`, MP4 `©alb`, ID3 `TALB` |
| Track title | `title`, MP4 `©nam`, ID3 `TIT2` |
| Author candidate | `albumartist` / `album artist`, MP4 `aART` / `©ART`, `artist`, ID3 `TPE1` / `TPE2` |
| Narrator | `narrator`, `readby`, `reader`, `composer`, ID3 `TCOM` |
| Disc / track number | `discnumber` / `disk` / `TPOS`; `tracknumber` / `trkn` / `TRCK` |
| Series / volume number | Readable `series`, `series_name`, `seriesname`, and `volume`, `series_index`, and related tags |

Current import has tag readers for supported MP3, FLAC, M4A/M4B, WAV, AIFF, and related inputs. Importing audio such as AAC, OGG, or OPUS does not guarantee that scanning reads its tags. These are candidate keys used across different formats, not a requirement to write every key into every file.

**A multi-track folder's title comes from its folder name or directory OPF, not one track's `album`.** A single audio file can use `album` as a title candidate; `title` primarily labels the track. Valid, non-generic, unique track titles can appear in the list; otherwise filenames are used. Author and narrator are separate fields. If artist contains a voice actor, that person may be recognized as the author; correct it through OPF or app editing.

### Minimal `ComicInfo.xml` example

Save this as UTF-8 `ComicInfo.xml` **inside** a CBZ/ZIP together with the page images:

```xml
<?xml version="1.0" encoding="utf-8"?>
<ComicInfo>
  <Title>Example Comic Vol.1</Title>
  <Series>Example Comic</Series>
  <Number>1</Number>
  <Writer>Alex Smith</Writer>
  <Penciller>Jamie Lee</Penciller>
  <Summary>The first volume's description.</Summary>
  <Publisher>Example Press</Publisher>
  <Tags>Adventure, Fantasy</Tags>
</ComicInfo>
```

Current scanning takes Writer as the author candidate, falling back to Penciller; it does not merge every creative role into the author field. Parsing Number and related fields does not mean every value is applied to book or resource display fields. Use resource editing or OPF to specify a volume number reliably. Putting the same XML inside a CBR, in an image folder, or naming it `Book.xml` does not produce the same automatic import behavior.

### Explicit reading, writing, and scanning are different operations

The app's **Recognize** action searches online sources and applies candidates; it is not an importer for arbitrary XML/JSON files. Explicit file-metadata interfaces can read files such as a directory's `ComicInfo.xml` or write selected formats. That does not extend automatic scanning support, or imply a matching button exists on every page. For ordinary use, follow the app editing, online recognition, and OPF methods below.

`.nfo`, `metadata.json`, and arbitrary `Notes.txt` / `Book.xml` files are not universal automatic metadata sources. If a TXT file meets scan rules, it may become another publication instead of describing the adjacent book. Use the exact OPF names below; on NAS/Linux, match the illustrated case rather than relying on Windows case tolerance.

## Adding and correcting information

### Method 1: Edit in the app

These instructions use the web interface and require the relevant management permission.

1. Open the whole book's action menu and choose **Edit** to open its metadata editor. Enter title, author, series name/index, tags, and description. Select or remove a custom cover, then save.
2. To change only one volume, use that resource's **Edit** action. Enter its volume title/number, description, publisher, publication date, language, ISBN, and identifier; audio resources also expose narrator. This form has no independent author or tag input; those fields belong to the whole book.
3. Use **Upload cover** on the resource menu to replace that resource's cover. Editing the whole book's cover does not replace this action. An ordinary intermediate folder's editor mainly changes that folder's title, description, and cover; it is not the whole-book editor.

Manually saved fields, including deliberately cleared values, are protected from simple replacement by later local recognition or rescanning. Correct a manual value by saving it again in the appropriate editor, or explicitly selecting and applying the required field in online recognition. Changing a displayed title does not rename the source file.

### Method 2: Search online and select fields

1. Open **Settings → Smart Organization**, configure and enable the required sources, and check their global order. AI requires additional configuration and enabling.
2. Choose **Recognize** from the whole book or selected resource's action menu. Check the target, enter title keywords, and search.
3. Compare candidate titles, authors, covers, and other information. Choose the correct result, select the fields to apply, and apply them. Resource recognition can also show explicitly labeled whole-book author, series, and tag fields. Selecting those changes the whole book, not an independent resource author.
4. Configure scheduled recognition or automatic processing of newly added books if needed. Scanning files is not the same as online recognition, and enabling processing for new additions does not immediately process the entire historical library.

With **Prefer local metadata** enabled, automatic organization mainly fills missing values in other fields; AI can correct unprotected titles and authors. Manual application follows your selected fields, so review the default selection before applying. Check organization records for recognition failures and import records for import failures; they are separate tasks.

### Method 3: Add an OPF sidecar

OPF is a separate UTF-8 XML file that supplies metadata to the formats above without rebuilding the original book. Minimal title/author example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<package xmlns="http://www.idpf.org/2007/opf"
         xmlns:dc="http://purl.org/dc/elements/1.1/"
         version="2.0" unique-identifier="book-id">
  <metadata>
    <dc:identifier id="book-id">local:sample-book</dc:identifier>
    <dc:title>Collected Stories</dc:title>
    <dc:creator>Alex Smith</dc:creator>
  </metadata>
</package>
```

For `Collected Stories.epub`, save it beside the book as `Collected Stories.opf`, not `Collected Stories.epub.opf` or `Collected Stories.opf.txt`. For a whole work folder, use `metadata.opf` inside that folder.

#### OPF names and lookup order

| Object being identified | First candidate | Second candidate | Third candidate |
| --- | --- | --- | --- |
| File `Work/Volume 1.epub` | `Work/Volume 1.opf` | `Work/metadata.opf` | `Work/Work.opf` |
| Directory `Work/` | `Work/metadata.opf` | `Work/Work.opf` | `Work.opf` beside the directory |

Scanning uses the **first existing OPF that can be read and parsed successfully**. If an earlier candidate is damaged or unavailable, later candidates are tried. Multiple valid OPFs are not merged field by field. Even if the first OPF contains only a title, the reader does not fetch the author from a later OPF; missing author information follows the embedded-metadata/name source order instead.

The reader does not recursively search arbitrary ancestor folders. A folder's `metadata.opf` can describe the whole work and also be a fallback for its direct files. If a folder contains unrelated books, use individual same-stem sidecars. Files with the same stem but different extensions may share one sidecar.

Give a collection and its volumes clear, separate information:

```text
library/
  Example Novel/
    metadata.opf        # Whole work: title, author, description
    cover.jpg           # Referenced by the whole-work OPF
    Volume 1.epub
    Volume 1.opf        # Volume title, publication information, number
    Volume 1.jpg        # Referenced by the volume OPF
    Volume 2.epub
    Volume 2.opf
```

Put the collection description in `metadata.opf` and volume descriptions in their individual sidecars. Without a volume sidecar, direct files can fall back to the directory OPF and display identical titles or descriptions; the app does not automatically invent distinct volume information.

#### Full example with series, narrator, and cover

This fictional example describes a second volume. Keep narrator information for an audiobook when appropriate; remove elements you do not need. Save as `Volume 2.opf` and place the referenced cover beside it as `Volume 2.jpg`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<package xmlns="http://www.idpf.org/2007/opf"
         xmlns:dc="http://purl.org/dc/elements/1.1/"
         xmlns:opf="http://www.idpf.org/2007/opf"
         version="2.0" unique-identifier="book-id">
  <metadata>
    <dc:identifier id="book-id">local:example-volume-2</dc:identifier>
    <dc:identifier opf:scheme="ISBN">9780000000002</dc:identifier>
    <dc:title>Example Novel Vol.2</dc:title>
    <dc:creator opf:role="aut">Alex Smith</dc:creator>
    <dc:creator opf:role="aut">Jamie Lee</dc:creator>
    <dc:contributor opf:role="nrt">Sam Taylor</dc:contributor>
    <dc:description>The second volume's description; sample text.</dc:description>
    <dc:subject>Science Fiction</dc:subject>
    <dc:subject>Adventure</dc:subject>
    <dc:language>en-US</dc:language>
    <dc:publisher>Example Press</dc:publisher>
    <dc:date>2024-05-01</dc:date>
    <meta name="calibre:series" content="Example Novel"/>
    <meta name="calibre:series_index" content="2"/>
    <meta name="cover" content="cover-image"/>
  </metadata>
  <manifest>
    <item id="cover-image" href="Volume 2.jpg" media-type="image/jpeg"/>
  </manifest>
</package>
```

| XML field | Information supplied |
| --- | --- |
| `dc:title`, `dc:creator` | Title and authors; repeat creator for multiple authors. Creators with no role or the aut/author role can supply authors |
| `dc:contributor opf:role="nrt"` | Narrator; keep this separate from authors |
| `dc:description`, repeated `dc:subject` | Description and separate tags |
| `dc:language`, `dc:publisher`, `dc:date` | Language, publisher, valid publication date |
| `dc:identifier`, an identifier with `opf:scheme="ISBN"` | General identifier and ISBN |
| `calibre:series`, `calibre:series_index` | Series name and current position, also supplying a current-volume number candidate; 2 is not a volume count |
| `meta name="cover"` and the matching manifest item | A cover image located relative to the OPF |

EPUB 3 collection information such as `belongs-to-collection` and `group-position`, plus some Ermao-specific extensions, is also supported. Extensions are not guaranteed to work in every other reader. Embedded title, series, and volume number participate separately in work/resource title selection; **Single books** preserves the publication's original title rather than forcing its series name into the book title.

Keep OPF files within 2 MiB and omit DOCTYPE/entity declarations. Escape `&` and `<` in text as `&amp;` and `&lt;`. Use a valid cover image no larger than 20 MiB. Its path is relative to the OPF's directory: do not use a URL, absolute path, `..`, or a link escaping the directory. A standalone `cover.jpg` is not a universal rule. TXT, FB2, and MOBI-family readers also try same-stem images, `cover.*`, and `folder.*` when an embedded cover is absent; that fallback does not apply to every resource type.

## Which source wins?

The default local order is **OPF file → embedded metadata → file path (the object's own name)**. Adjust and save it under **Settings → Smart Organization → Local metadata recognition order**. “File path” does not mean inferring an author from the entire ancestor path.

Each field independently takes the first valid value in priority order, falling back only when missing. For example, `Collected Stories.epub` embeds title “Collected Stories” and author “Alex Smith,” while `Collected Stories.opf` supplies only title “Collected Stories (Collector's Edition)”:

| Field | Result | Source |
| --- | --- | --- |
| Title | Collected Stories (Collector's Edition) | Same-stem OPF |
| Author | Alex Smith | Embedded EPUB metadata |

An empty OPF element generally means the source supplies no value; it is not an instruction to clear other sources. To deliberately clear a field, save an empty value in the app editor. An author in a filename does not unconditionally override OPF or embedded authors.

Manual field protection, whole-book/resource ownership, and online fill-missing rules still apply after changing local source order. Editing an OPF and rescanning is not a way to force replacement of a manually saved title.

## Applying changes and saving to files

### After adding OPF or changing files

1. Finish writing the OPF, publication, and referenced images into the actual library directory. Confirm that the server can read them; in Docker this must be the mounted library location.
2. Wait for automatic scanning or start a scan in library settings. To complete or retry an import, use **Continue import** at the corresponding content entry and check **Import Record**.
3. Wait for import and local recognition to finish, then refresh the whole-book and target-resource details. A visible file does not mean all metadata processing has completed.
4. Run **Recognize** or check organization records if you also need online enrichment. Rescanning does not mean querying every online source again.

Use the editor when only display information needs correction. Moving or renaming originals does not guarantee that progress and associated information migrate; follow [Backup and Recovery](en-US-Backup-and-Recovery) before bulk changes.

### App records, OPF sidecars, and embedded writes

| Operation | Actual effect |
| --- | --- |
| Edit in the app / apply recognition results | Updates the selected system fields; does not itself rename files or mean embedded source-file tags have been rewritten |
| Enable automatic saving of metadata changes to OPF sidecars | Subsequent book/resource metadata changes asynchronously produce OPF and separate cover files. Directory targets use `metadata.opf`; file targets use the same stem with `.opf`. Original book assets remain unchanged |
| Explicit file-metadata writeback | A separate operation modifying selected files or sidecar targets, limited by supported formats, fields, and permissions. Read support does not imply write support |

Automatic OPF saving observes changes after enabling; it does not immediately export the whole library. Already queued work continues after disabling it. If queue capacity is exceeded, system metadata can still be saved while that batch's OPF work is discarded with a system warning. “Saved in the app” therefore does not prove the OPF exists on disk. A read-only library cannot accept sidecar writes; check processing results and logs.

## Why information is missing or unchanged

| Symptom | Check first |
| --- | --- |
| Missing author | Use an explicit author name; do not rely on ancestor folders or TXT body text. Check OPF `dc:creator` and actual embedded tags |
| Filename is corrected, but title is unchanged | OPF/embedded priority, manually protected fields, and completion of scanning/local recognition |
| A volume is correct, but the whole book has no author | Multi-resource books do not arbitrarily inherit one volume's metadata. Add a work-folder `metadata.opf` or edit the whole book |
| Several volumes show the same title/description | They may all use a shared directory OPF. Add per-file sidecars or edit resources individually |
| Changes to a later OPF have no effect | An earlier valid OPF may already be selected. Multiple sidecars are not merged; check lookup order |
| `ComicInfo.xml` has no effect | It must be inside CBZ/ZIP for this automatic path. Image folders and CBR/RAR do not follow the same scanning rule |
| Audiobook title resembles a track name, or author is a voice actor | Distinguish title from album and inspect artist/albumartist. Use directory OPF for multi-track books and a separate narrator field |
| Tags are not separated as expected | Use one OPF `dc:subject` per tag; do not assume every format splits one string identically |
| Missing cover | Match OPF item IDs, relative paths, filename case, and readable valid images. A standalone `cover.jpg` is not a universal guarantee |
| XML exists but is skipped | Check actual extension, UTF-8 encoding, XML syntax, namespaces, size, permissions, and symbolic links; inspect system logs |
| App save succeeds, but OPF is absent | Check the automatic-save setting, subsequent changes, processing queue, directory write permission, and system warnings |

If the publication itself was not imported, first check the library, scan rules, and import records using [Importing and Organizing](en-US-Import-Guide). Changing an extension or uploading the same file repeatedly does not add metadata.
