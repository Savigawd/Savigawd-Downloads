# Changelog

All notable changes to Installia are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.0.0] — 2026-12-30

First public release.

### Added
- **PC Snapshot:** Win32, Store and portable apps mapped to WinGet; games across nine launchers; hardware and vendor drivers; startup apps; 30+ Windows preferences; browser profiles, bookmarks and extensions; developer tools, VS Code extensions, npm globals and dotfiles; environment variables with secret redaction; fonts; Wi-Fi profiles; licensing and pending-restart state.
- **Recovery Profile:** a versioned JSON (`installia.profile` v1) with per-item selection, plus a shareable export that removes personal details.
- **Snapshot history:** comparison between snapshots and scheduled snapshots through Task Scheduler.
- **Reinstall Readiness:** risk levels for personal folders, media, game saves, app configs, dev projects, keys and custom `C:\` folders. Destination checks warn when a backup would sit on the Windows drive or on the same disk as Windows.
- **Backups:** checksummed (SHA-256), resumable, pausable and cancellable, with excludes, a free-space check and later verification.
- **Personal Recovery Kit:** includes the portable app, the profile, a standard `winget import` file, configs, bookmarks, wallpaper, fonts, power plan, an encrypted vault (AES-256-GCM + scrypt), optional offline installers, a printable checklist and `Start Installia.cmd`.
- **Restore:** you choose every item; conflict policy is skip, keep both or overwrite; progress is shown step by step and installs can be retried; a verification scan runs afterwards; the results can be exported as an HTML report.
- **App Library:** 164 curated apps, all validated against WinGet, plus live WinGet search, size estimates and an Updates tab. The install queue supports pause, resume, cancel, retry and per-install logs.
- **Gaming Essentials:** one-click Gaming Ready. Older-game runtimes are opt-in. GPU driver tools come from official vendors only, with board support links.
- **Setup Profiles:** Gamer, Developer, Content Creator, Office and Minimal are built in. Profiles can be created, edited, duplicated, exported and imported (WinGet export files are accepted), or captured from a snapshot.
- **Smart Recommendations:** each recommendation has an action button.
- **Failed installs:** WinGet errors are explained in plain language, including HTTP download errors such as a 404 from a removed installer. Every failed install links to the publisher's official download page.
- **App icons:** logos for catalogue apps are bundled, and installed apps use their own icon (Store logo, registered DisplayIcon or main .exe).
- **Interface:** an activity timeline, dark and light themes, reduced motion, demo mode with fictional data, an NSIS installer and a portable exe.
