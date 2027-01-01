# Lifetrace 1.0.0 — release notes

First public release.

## Highlights

- Local, private activity history for Windows 10/11: apps, window titles, websites (with the
  companion extension) and files, each opt-in during onboarding.
- Timeline with minute → month zoom, sessions, expandable events and before/after context.
- Universal search with an offline natural-language parser and a global shortcut
  (`Ctrl+Alt+Space`).
- Applications, Files, Websites and Projects libraries; Calendar heatmaps; Session replay;
  Insights with period comparisons and CSV / PDF export.
- Privacy center: pause, private mode, exclusions, per-app title hiding, domain-only mode,
  retention, targeted and complete deletion, JSON/CSV export.
- Optional AES-256 database encryption with a Windows-DPAPI-protected key.
- Tray icon with a recording-state indicator, start with Windows, close-to-tray, crash recovery,
  weekly encrypted backups.
- Per-user NSIS installer (no admin prompt), MSI, and a portable ZIP with a documented,
  self-contained data folder.

## Known limitations

- **Files:** Windows Recent Items only lists files opened through the shell or standard Open
  dialogs; files opened by apps that bypass them appear only if their name shows in the window
  title (labelled *inferred*) or they change in a watched folder.
- **Websites:** need the extension in each browser; other browsers count as app time only. The
  Chromium extension is loaded unpacked; Firefox requires a signed build for permanent installs.
  Active time per tab is based on window focus and idle signals, so it's best effort.
- **Encryption** ties the database to your Windows account on this PC (by design). Export before
  reinstalling Windows or moving PCs.
- **Unsigned binaries:** SmartScreen may warn on first run.
- **Protected processes:** a few processes (some anti-cheat or system-protected apps) refuse even
  limited query access, so Lifetrace can't read their program path or icon. Their time is then
  not attributed to an app.
- No local AI assistant is bundled; search is rule-based and fully offline.
