# Dizkora benchmarks

These are real measurements from one machine, run with [`bench/run-benchmark.ps1`](../bench/run-benchmark.ps1).
They are not a general claim that Dizkora is faster or slower than any other tool. Run the script on your own
hardware to get your own numbers.

## Test system

| | |
|---|---|
| CPU | Intel Core i7-13620H (16 logical processors) |
| OS | Windows 11 (build 26300) |
| Volume | `C:\`, NTFS, 456 GiB, 278 GiB used, about 1.2 million files and 246,000 folders |
| Dizkora | 1.0.0, `Dizkora.Bench` (Release build, the same scanning code as the app) |
| Reference | WizTree 4.35, the established MFT-based analyzer |
| Date | 2026-12-31 |

## Speed and memory

Three runs each, back to back, in one elevated session. "Peak WS" is the process's peak working set.

| Tool and method | Run 1 | Run 2 | Run 3 | Peak WS |
|---|---|---|---|---|
| Dizkora, NTFS MFT (admin) | 3.53 s | 1.74 s | 1.66 s | 291–313 MB |
| Dizkora, directory walk (admin) | 7.38 s | 8.70 s | 4.27 s | 242–293 MB |
| WizTree 4.35, MFT, CSV export of folders | 4.93 s | 3.34 s | 3.31 s | 642 MB (sampled) |

What the numbers mean:

- **This is not a like-for-like comparison.** Dizkora's time covers reading the MFT and building the in-memory tree
  inside an already running process. WizTree's time is the wall-clock time of a whole `WizTree64.exe /export`
  process, so it also includes starting the program and writing a 41 MB CSV file. The scan-only gap is therefore
  smaller than the table suggests, and these measurements cannot say by how much.
- WizTree's peak memory was sampled every 50 ms from outside the process, so the real peak may be a little higher.
- Dizkora's in-memory tree for this volume took about 170 MB (56 bytes per entry plus names).
- Without administrator rights, Dizkora uses the directory walk. In an earlier non-elevated run on the same volume,
  the first (cold-cache) walk took 34.6 s and a warm repeat took 3.5 s. Cold-cache performance depends heavily
  on the disk and on what Windows has cached.

## Accuracy

Every folder in WizTree's export (245,842 folders) was looked up in a Dizkora MFT scan of the same volume, and
their sizes were compared (`Dizkora.Bench compare C:\ wiztree.csv --list 40`).

| | Dizkora (MFT) | WizTree | Difference |
|---|---|---|---|
| Files | 1,208,302 | 1,207,528 | +0.06 % (files created between the runs) |
| Space on disk (allocated) | 299,322,142,720 B | 298,318,229,504 B | +0.34 % |
| Volume used, reported by Windows | 298.6 GB | | |
| Size (logical) | 304,373,376,608 B | 326,180,008,153 B | −6.7 % |
| Folders with identical size | 223,840 of 245,842 (91 %) | | |

**Space on disk agrees within 0.34 %**, and Dizkora's total matches what Windows reports as used. The remaining
difference comes from files that changed between the two scans, for example Dizkora's own build output and the
benchmark's own result files.

**The logical size differs because of hard links.** Windows uses hard links heavily (WinSxS, System32, Edge and
WebView2 versions, Store apps), and so do developer tools such as rustup. WizTree adds a file's size once for each
of its names. Dizkora counts each file once, in the folder of its first name, and lists the other names as
hard-link entries that do not add to folder totals. One folder shows the difference exactly: `%UserProfile%\.cargo\bin`
contains 14 names for a single 12,839,424-byte file. WizTree counts it 14 times and Dizkora once. The difference,
13 × 12,839,424 = 166,912,512 bytes, is exactly the gap the comparison reported for that folder. Every folder
with a large difference was of this kind. Because Dizkora counts each file once, its total is close to the space
actually in use. Summing every name would make the total larger than the volume's used space.

### A bug the benchmark found

The first comparison run showed Dizkora reporting **734 GiB on disk on a volume with 278 GiB used**. The excess
was almost exactly the volume size. The cause was the NTFS metafile `$BadClus`: its named `$Bad` stream nominally
spans the whole volume using sparse runs, and the scanner had added its allocation to the total. This is fixed in
1.0.0 and covered by the test `MftScannerTests.BadClus_stream_spanning_the_volume_is_not_counted`. The table above
was measured after the fix.

## Known differences between scan methods

| | NTFS MFT (administrator) | Directory walk (standard user, other file systems) |
|---|---|---|
| Hard links | Counted once; other names listed | Each name counted. On this volume the total was 323 GB, against 304 GB from the MFT |
| Space on disk | Exact, from the MFT attributes (compression, sparse files, alternate streams) | Estimated from file size and cluster size. Hard links counted for each name. Compressed and sparse files use the compressed size Windows reports |
| Protected folders | Everything on the volume | Folders the user cannot open are counted as inaccessible (11 when elevated, about 600 for a standard user on this machine) |
| Scanning a subfolder | Reads the whole volume's MFT, then shows the subfolder | Walks only that folder |

## Reproducing

```powershell
# From an elevated PowerShell in the repository root
powershell -ExecutionPolicy Bypass -File bench\run-benchmark.ps1 -Volume C:\ -Runs 3 -OutDir bench\results
```

The script builds `Dizkora.Bench` in Release, runs both Dizkora scan methods, times WizTree when it is installed
at the default path, and runs the per-folder accuracy comparison. Results go to `bench\results` (ignored by git,
because the per-folder output contains local paths).
