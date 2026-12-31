# Dizkora release notes

## 1.0.0 (2026-12-31)

First public release.

### Scanning
- NTFS Master File Table scanner for administrators. It reads the MFT in large sequential chunks and parses records in
  parallel. It handles extension records and attribute lists, fragmented MFTs, compressed and sparse files,
  alternate data streams, hard links and reparse points. Torn records are detected through update-sequence fixups.
- A parallel directory-walk fallback for standard users, FAT32, exFAT, ReFS, USB drives and network folders. It
  reports inaccessible folders, flags junctions and symbolic links without following them, and gets compressed and
  sparse sizes from Windows.
- A compact tree of 56 bytes per entry. Measured on 1.2 million files: about 1.7 s and about 300 MB peak working set
  with MFT scanning. See [docs/BENCHMARKS.md](docs/BENCHMARKS.md).

### Views
- Home: drive cards, folder scan, recent scans.
- Explorer: folder navigator, treemap, contents table and inspector, kept in sync; preview; export.
- Insights: drive overview, categories, file types, age profile.
- Largest files and folders; Search with filters for size, age, type, extension and path.
- Storage history with snapshots, a growth chart and two-snapshot comparison.
- Cleanup assistant, Duplicate finder, AppData explorer, App storage analyzer.
- Settings: theme, size units, size basis, scan method, automatic snapshots, logging, data folder.

### Safety
- Review-and-confirm for every removal. The Recycle Bin is the default; permanent deletion needs a second acknowledgement.
- A safety guard for system locations, profile roots and drive roots, re-checked right before each removal.
- Link-safe deletion: junctions and symbolic links inside a folder are removed as links and never followed.
- Duplicate removal refuses to remove every copy in a group.

### Packaging
- Self-contained x64 builds: an installer (per-user by default, all users optional), a single-file portable exe, and a zip of the app folder.
- A Savigawd.com link at the bottom left of the sidebar, on every page.
- No telemetry, accounts or network access.

### Fixed during release testing
- The MFT scanner counted the `$BadClus:$Bad` stream, which nominally spans the whole volume, as space on disk.
  On the test machine this reported 734 GiB used on a volume with 278 GiB used. It now matches the volume's used space within 0.34 %.
- Two history snapshots saved within the same second overwrote each other.
- Cleanup findings taken from the scan (large old files, stale `node_modules`) now report space on disk, which is
  what removing them frees, instead of logical size.
- The scanned folder itself can no longer be deleted from inside its own view.

### Known limitations
- The directory walk counts each hard-link name, and its space-on-disk figure is an estimate.
- When you scan a single folder with MFT scanning, the whole volume's MFT is still read.
