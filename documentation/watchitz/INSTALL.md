# Installing Watchitz

## 1. Install the app

Pick one; they're the same app:

- **Installer** `Watchitz-<version>-setup.exe`: a normal installed app with Start menu and desktop
  shortcuts and an uninstaller.
- **Portable** `Watchitz-<version>-portable.exe`: one file that runs from anywhere without installing.
- **Zip** `Watchitz-<version>-win-x64.zip`: unzip anywhere and run `Watchitz\Watchitz.exe`. Starts
  faster than the portable file.

All three keep your library in `%APPDATA%\Watchitz`, so you can switch between them.

For the installer:

1. Run `Watchitz-<version>-setup.exe`.
2. **"Windows protected your PC"?** The installer isn't code-signed yet, so Windows SmartScreen may
   warn about an unrecognized app. Click **More info → Run anyway**. (Only do this with a copy
   you got from Savigawd.)
3. Choose where to install (the default is fine) and finish. Watchitz opens and asks: **Series or
   Movies?**

Watchitz installs just for your Windows account and needs no administrator rights. It adds Start
menu and desktop shortcuts.

You can now use Watchitz fully by hand: search for shows in **Discover**, add them to your library
and tick off episodes.

## Movies

Switch to **Movies** (the switch at the top of the sidebar). Open **Discover**, type a
title and press **Watchlist** or **Watched**. No account or key is needed.

## 2. Optional: the browser helper (automatic tracking)

The helper is a tiny Chrome/Edge extension. It is Beta and not yet verified on any live service.
It notices the episode you're playing on a streaming site and tells the Watchitz app on your PC. It is not on the Chrome Web Store, so it's
loaded as an "unpacked" extension:

1. In Watchitz, open **Settings → Browser helper** and click **Show helper folder**.
   (Or unzip `Watchitz-Helper-<version>.zip` somewhere you'll keep it.) The portable app copies the
   helper to `%APPDATA%\Watchitz\Watchitz Helper` first, so the folder stays put.
2. In Chrome, go to `chrome://extensions` (in Edge: `edge://extensions`).
3. Turn on **Developer mode** (top right in Chrome, left side in Edge).
4. Click **Load unpacked** and choose the helper folder.
5. Watchitz asks **"Connect the browser helper?"**. Click **Allow**. This happens once per helper.

Pin the helper's icon if you like: its popup shows whether it's connected to the app.

**Keep Watchitz running** (it lives in the tray when you close the window) so the helper can reach
it. If the app is closed, the helper keeps your latest progress for up to 7 days and sends it the
next time Watchitz opens.

Chrome may show a banner about developer-mode extensions when it starts. That's normal for
extensions loaded this way; dismiss it.

## Start with Windows

Settings → App → **Start with Windows** opens Watchitz quietly in the tray when you sign in.

## Updating

Run the newer installer (or replace the portable file or zip folder); your library is kept. If you loaded the helper from the helper folder,
click the reload icon on its card in `chrome://extensions` after updating.

## Uninstalling

Use Windows **Settings → Apps → Installed apps → Watchitz → Uninstall** (for the portable or zip
version, just delete the file or folder). Your library is kept in
`%APPDATA%\Watchitz` in case you reinstall. Export a backup first if you want one, then delete that
folder to erase everything. Remove the helper from `chrome://extensions`.

## Troubleshooting

- **Helper says "Watchitz isn't running"**: open Watchitz (check the tray).
- **Helper says "Allow this helper in Watchitz"**: open Settings → Browser helper in the app and
  click **Allow**.
- **Settings says the helper connection is unavailable**: another program is using port 47631.
  Close other copies of Watchitz and restart it.
- **An episode didn't track**: mark it by hand, and check the site is turned on under
  Settings → Streaming sites. All sites are Beta and not yet verified on the live services.
