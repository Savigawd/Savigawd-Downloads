# Sursh 1.0.0: first release

*Find anything. Remember nothing.* This is a private, local search engine for Windows by Savigawd.

## What's in it

**Search**
- Natural-language queries. Sursh understands file kinds, dates ("last Tuesday", "in March", "this year"), date roles ("taken", "downloaded", "modified"), sizes ("larger than 1 GB"), folders, drives and extensions. Each understood part is shown as a chip you can switch off.
- Hybrid ranking blends fuzzy filename matching, full-text search (SQLite FTS5), typo correction from the index's own vocabulary, metadata filters and optional meaning search.
- Every result explains why it matched, with highlighted excerpts and page numbers.
- Results update while you type. Meaning-based results arrive in a second pass without blocking.
- Modes: All, Files, Documents, Images, Videos, Code. Filters: kind, extension, date, size, drive, folder, hidden files and sort order.

**Content**
- Reads PDF (text and scanned), DOCX, XLSX/XLS/ODS, PPTX, ODT/ODP, EPUB, RTF, TXT, Markdown, CSV, JSON, HTML/XML and 100+ source-code and config file types.
- Uses Windows' built-in OCR for screenshots, photos of documents and scanned PDFs, plus EXIF dates and camera data.
- Reads audio and video metadata: duration, resolution, artist and album.

**Optional local AI** (off until you download a model)
- MiniLM text embeddings power meaning search ("notes about saving money").
- CLIP image embeddings power picture search ("a black car") and look-alike search: drop a picture on the window.
- Downloads are verified by size. Models run on the CPU through Candle and never send anything anywhere.

**Quick search**
- A global overlay, `Ctrl+Space` by default (configurable), works with the keyboard alone and has a preview pane, category switching (Tab) and recent searches.

**Beyond search**
- Ask a file: answers come only from the file's own passages, cited by page. Questions it can't answer say so.
- Related files (same name family, same folder and time, similar content or pictures).
- Exact duplicates by content hash; near-duplicate photos by perceptual hash with pixel verification.
- Saved collections that update themselves.
- Pinned files, favorite folders, recent files and optional search history.

**Indexing**
- Incremental and multithreaded. A file-system watcher keeps the index current within seconds; an hourly reconciliation catches anything missed.
- Low CPU/IO priority, adjustable speed and thread count, pause/resume and an automatic pause on battery.
- Handles disconnected drives (results are kept and marked offline), unreadable folders and locked files without stopping.
- Measured on a test machine: 150,000 files in 36 s (214 MB peak), with search p95 under 25 ms.

**Privacy and safety**
- Offline by default, with no account, telemetry or API keys.
- System and credential folders are excluded by default.
- Programs and scripts are never run automatically; opening one asks first.
- Nothing is deleted without you: removal goes to the Recycle Bin after confirmation.
- One click deletes the index, or the index plus all history.

## Install

- `Sursh-Setup-1.0.0.exe`: per-user installer, no admin rights needed.
- `Sursh-Portable-1.0.0.exe`: one file that runs from anywhere. Data stays next to it in `SurshData\`.
- `Sursh-1.0.0-win-x64.zip`: the app as a plain folder. Unzip and run `Sursh\Sursh.exe`; data stays in the folder.

## Known limitations

- Windows x64 only.
- OCR quality depends on the Windows OCR language packs installed. Handwriting is not supported.
- Meaning search needs the optional model download, which is 90 MB for text and 605 MB for pictures.
- Old binary Office formats (.doc, .ppt) are indexed by name and properties only. .xls is read.
- The installer is not code-signed, so Windows SmartScreen may warn on first run.
