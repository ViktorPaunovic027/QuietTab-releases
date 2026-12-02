<p align="center"><img src="assets/quiettab.png" width="96" alt="QuietTab icon"></p>

# QuietTab

A lightweight Windows browser for keeping links open while you game.

- **Background links cost almost nothing.** Links you open in the background wait as tab entries
  and only load when you click them.
- **Gaming Mode** puts hidden tabs to sleep, and the visible page too while the window is
  minimized. Tabs playing audio, in a call, downloading, or marked **Keep Awake** are left alone.
- **Unload** frees a tab's memory completely. Clicking the tab loads it again.
- **Updates itself.** New versions download in the background and install when you close QuietTab.

## Download

**[Download the latest QuietTab installer](https://github.com/ViktorPaunovic027/QuietTab-releases/releases/latest)**:
open the latest release and click `QuietTab-Setup-<version>.exe` under **Assets**.

1. Run the installer. No administrator rights are needed.
2. Windows may show **"Windows protected your PC"**, because the installer isn't code-signed. Click
   **More info → Run anyway**.
3. QuietTab gets a Desktop shortcut and a Start-menu entry. Uninstall it from **Settings → Apps**.

**Requirements:** Windows 10 (1809 or newer) or Windows 11, 64-bit. QuietTab uses Microsoft's
WebView2 runtime. Windows 11 already has it; on older PCs the installer downloads it.

**Check your download (optional):** each release lists the installer's SHA-256 fingerprint. In
PowerShell, `Get-FileHash .\QuietTab-Setup-<version>.exe` should print the same value.

## Updates

QuietTab checks this page once a day. When a new version is out, a download-arrow button appears in
the toolbar. The update installs when you close QuietTab, or right away if you click the button
and choose **Restart and update now**. Your tabs come back after the update.

This repository holds releases only.
