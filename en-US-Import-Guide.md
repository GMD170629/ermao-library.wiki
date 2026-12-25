# Importing books and volumes

[Home](Home) · [简体中文](zh-CN-Import-Guide)

Should two volumes sit side by side, or behind one cover? Try the same folder with either layout in mind.

```text
Study/
  Seaside.txt
  Mountain Walks/
    01 Spring.epub
    02 Summer.epub
```

| Layout for Study | What appears |
| --- | --- |
| Single books | Three books. Each EPUB gets its own entry, even in a subfolder. |
| Volumes | Two books. Open Seaside directly or choose a volume inside Mountain Walks. |

**Volumes groups by the first folder below the library root.** If those folders are categories like Fiction and History, choose Single books. Alternatively, add Fiction as a library with one folder per work. Try a small sample first. A populated library locks its path and layout.

## Add a folder

Choose **Add library** during setup. From the home page, open **Account & Settings** at the bottom left.

- **v1.8.0** — Library Sources & Imports → Library → Add library.
- **Development build** — Library settings → Library sources → Add library.

Enter a name such as Study, select a folder the server can read and pick the layout above. In the wizard, select **Add**, then **Confirm** on the library list.

## Bring in the books

If the files are already in the folder, wait for the scan. For files on your computer, choose **Upload Books** and a writable destination. You only need to do one of these.

**Seeing zero books at first?** Scanning and importing are separate jobs. Look up the filename, wait for its import to finish and check the recent additions on the home page. Before scanning manually, check that the disk is online and the folder opens. A scan can remove entries confirmed missing.

| Task | v1.8.0 | Development build |
| --- | --- | --- |
| Check progress or failures | Library Sources & Imports → Import Record | Tasks and history |
| Scan a folder | Library Sources & Imports → Library → Scan | Library settings → Library sources → Scanning and indexing → Scan now |

## Comics and audiobooks

Keep the pages or tracks of one book together. Even with Single books, a folder of images or tracks can form one book.

```text
Comics/Small Town/001.jpg
Comics/Small Town/002.jpg

Audiobooks/Night Flight/CD1/001.mp3
Audiobooks/Night Flight/CD1/002.mp3
Audiobooks/Night Flight/CD2/001.mp3
```

Add Comics and Audiobooks as separate libraries. Pad numbers to the same width and give each story its own folder. If the grouping looks right but a title or cover is wrong, [edit the book details](en-US-Naming-and-Metadata).
