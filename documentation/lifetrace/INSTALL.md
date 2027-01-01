# Installing Lifetrace

Requirements: Windows 10 (1809+) or Windows 11, 64-bit. Lifetrace uses the Microsoft Edge
WebView2 runtime, which ships with Windows 11 and current Windows 10. If it's missing, the
installer offers to download it from Microsoft.

## Option A: installer (recommended)

1. Run `Lifetrace-1.0.0-setup.exe`. It installs for your Windows account only
   (`%LOCALAPPDATA%\Programs\Lifetrace`), so no administrator prompt is needed.
   An MSI (`Lifetrace-1.0.0-x64.msi`) is also provided for managed deployment.
2. Lifetrace opens to onboarding. Choose what to record; nothing is recorded before you press
   **Start**.
3. Lifetrace keeps running in the tray when you close the window. Right-click the tray icon to
   pause, switch to private mode or quit.

The builds are not code-signed, so Windows SmartScreen may show "Windows protected your PC".
Choose **More info → Run anyway** if you trust the source. Check the file against
`SHA256SUMS.txt`:

```powershell
Get-FileHash .\Lifetrace-1.0.0-setup.exe -Algorithm SHA256
```

## Option B: portable

1. Extract `Lifetrace-1.0.0-portable.zip` anywhere you can write to (a USB drive works).
2. Run `Lifetrace\Lifetrace.exe`.
3. All data goes to `Lifetrace\LifetraceData\`. The `lifetrace.portable` file next to the exe is
   what enables this; delete it and Lifetrace uses the installed-mode folder instead.

With encryption on, a portable data folder only opens under the same Windows account on the
same PC (DPAPI). Turn encryption off if you want to carry your history between computers.

## Website history: the browser extension

Website history is optional. It needs two one-time steps per browser.

1. **Connect:** Lifetrace → *Settings & Privacy → Browser extension* → **Connect** next to each
   browser. This registers Lifetrace's connector (`lifetrace-bridge.exe`) for your account.
2. **Install the extension:** click **Open extension folder**, then:
   - **Chrome / Edge / Brave:** open `chrome://extensions` (`edge://extensions`,
     `brave://extensions`), enable **Developer mode**, click **Load unpacked**, choose the
     `chromium` folder. The extension ID is `ikoiailkjkalmlbpkjcbabbagogcodmp`; Lifetrace's
     connector only talks to that ID.
   - **Firefox:** open `about:debugging#/runtime/this-firefox`, **Load Temporary Add-on…**, pick
     `firefox\manifest.json`. Firefox removes temporary add-ons on restart; permanent installs
     require a Mozilla-signed build (see README, *Signing the Firefox extension*).
3. Click the Lifetrace toolbar icon. It should say **Recording**. Leave "Allow in
   Incognito/InPrivate" off (the extension refuses private windows regardless).

Browsers without the extension are still counted as app time, just without site details.

## Start with Windows

Enable it during onboarding or in *Settings & Privacy → General*. Lifetrace registers a
per-user startup entry (`HKCU\...\Run`) that launches it minimized to the tray.

## Uninstall

*Settings → Apps → Installed apps → Lifetrace → Uninstall.* Your data folder
(`%LOCALAPPDATA%\com.savigawd.lifetrace`) is kept. Delete it to remove your history. Disconnect
browsers in Lifetrace first to remove their registry keys.
