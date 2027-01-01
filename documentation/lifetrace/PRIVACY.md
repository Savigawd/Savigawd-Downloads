# Lifetrace privacy

Lifetrace is a personal activity history that runs entirely on your PC. This document
describes exactly what it records, where that data goes, and how to control or remove it.

## The short version

- **Local only.** No account, no servers, no cloud sync, no analytics, no telemetry, no
  auto-update pings. Lifetrace makes no network requests of its own.
- **Opt-in.** Nothing is recorded until you finish onboarding and turn a source on.
- **Visible.** The tray icon shows the recording state at all times (red dot = recording,
  amber = paused, grey = private mode), and so does the sidebar.
- **Yours to delete.** Delete single entries, an app's or site's history, a date range, or
  everything. Set automatic retention.

## What each source records

| Source | Recorded | Never recorded |
|---|---|---|
| **Apps & windows** (opt-in) | Foreground app (name, path, icon), start/end time, active duration, window title (optional, per app too), the time zone offset at that moment | Keystrokes, typed text, clipboard, screenshots, screen or audio contents, background apps |
| **Websites** (opt-in, needs the extension) | Domain, page title and full address (or domain only, if you choose), browser, visit time, active time | Incognito/InPrivate/private windows, page contents, form data, passwords, cookies, tokens, local storage, history from before the extension was installed |
| **Files** (opt-in) | File name and path, the time Windows reported it in *Recent Items*, file names shown in window titles (labelled *inferred*), creates/modifies inside folders **you** choose to watch | File contents, drive scans, anything outside those three sources |

Idle time (no input for your chosen number of minutes), locked screens, sleep and shutdown
are not counted as activity. Lifetrace checks for idleness with the standard Windows "last
input time" API, which reports *when* you last used the mouse or keyboard, not *what* you typed.

With "count watching and listening as active" on, Lifetrace also asks Windows whether an app
is keeping the display awake (for example a video player) or running full-screen. It never
listens to audio.

## How Lifetrace observes activity

- **Apps:** standard accessibility window events (`SetWinEventHook` for foreground changes and
  title changes of the foreground window only), session lock/unlock notifications, and power
  notifications. No keyboard or mouse hooks, no DLL injection, no drivers, no elevation.
- **Websites:** an extension you install yourself sends the active tab's address and title to
  Lifetrace through the browser's official *native messaging* channel. The extension declares
  `"incognito": "not_allowed"`, checks `tab.incognito` itself, and has no network access of
  its own. The connector program relays messages over a named pipe that only accepts local
  connections from your Windows user.
- **Files:** the Windows *Recent Items* folder (shortcuts Windows creates itself), window titles
  already recorded above, and `ReadDirectoryChangesW` on folders you explicitly add.

## Where data is stored

- **Installed:** `%LOCALAPPDATA%\com.savigawd.lifetrace\`
- **Portable:** a `LifetraceData\` folder next to `Lifetrace.exe` (when a `lifetrace.portable`
  file sits beside the exe). Nothing is written elsewhere, with one exception: if you
  *connect a browser*, Windows requires a per-user registry key
  (`HKCU\Software\<browser>\NativeMessagingHosts\com.savigawd.lifetrace`) that points at the
  connector. **Disconnect** removes it.

| File | Contents |
|---|---|
| `lifetrace.db` (+ `-wal`, `-shm`) | The SQLite database: activity, visits, files, settings, categories, projects, exclusions, recent searches |
| `lifetrace.key` | The database key, encrypted with Windows DPAPI for your account (only when encryption is on) |
| `backups\` | Automatic weekly backups (the 2 most recent) and a backup taken before each schema upgrade; encrypted like the main database |
| `logs\` | Diagnostic log, rotated at 2 MB. Contains errors and state changes, **never** window titles, addresses or file names |
| `native-host\` | Native-messaging manifests for connected browsers |

Each Windows account has its own separate data folder and history.

## Encryption

When enabled (recommended during onboarding), the whole database file is encrypted with
AES-256 (SQLite3 Multiple Ciphers). A random 256-bit key is generated with the Windows
cryptographic RNG and stored only in encrypted form, protected by DPAPI for your Windows
account. Consequences:

- Other Windows accounts on the PC cannot read your history, and a copied database is
  unreadable on another PC.
- If you reinstall Windows or move to a new PC, the old database can't be opened. Use
  **Settings & Privacy → Data & storage → Export** first.
- Exports (JSON/CSV/PDF) are plain files. Store them carefully.

## Controls

- **Pause** for 15 min / 1 h / 4 h / until resumed, from the tray or the sidebar.
- **Private mode**: nothing is recorded, and that period is never backfilled later (file
  Recent Items from a paused or private period are skipped on resume).
- **Exclusions** for apps, websites (including subdomains), folders and window-title keywords.
  By default, windows whose title contains *InPrivate*, *Incognito* or *Private Browsing* are
  recorded as "Private window" without a title.
- **Per-app title hiding** and **domain-only** website mode.
- **Retention**: 30 days to forever; applied daily.
- **Delete**: single activities, a file's entries, an app's or site's history, a date range, or
  everything (also removes backups).
- **Export** everything as JSON or CSV.

## Uninstalling

The installer removes the program. Your data folder is left in place so a reinstall keeps your
history; delete `%LOCALAPPDATA%\com.savigawd.lifetrace` to remove it, or use
**Delete all history** before uninstalling. Disconnect browsers first to remove their registry keys
(or delete the keys listed above).
