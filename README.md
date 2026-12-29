![NimBazaar for Windows: the desktop app showing the marketplace home page.](docs/assets/banner.png)

<div align="center">

[![Latest version](https://img.shields.io/github/v/release/Kamran534/nimbazaar-desktop?label=version&color=0C3C8A)](https://github.com/Kamran534/nimbazaar-desktop/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20and%2011-0C3C8A)
![Electron](https://img.shields.io/badge/built%20with-Electron-0C3C8A?logo=electron&logoColor=white)

**[Download the installer](https://github.com/Kamran534/nimbazaar-desktop/releases/latest/download/NimBazaar-Setup.exe)** · [Portable version](https://github.com/Kamran534/nimbazaar-desktop/releases/latest/download/NimBazaar-Portable.exe) · [All versions](https://github.com/Kamran534/nimbazaar-desktop/releases)

</div>

NimBazaar is a marketplace for Pakistan that works the other way round: buyers post what they want and what they will
pay, and sellers compete with bids. This is the home of its Windows app. Download it here; the source code is kept in a
separate private repository.

## Which file do I need?

| File | Choose it if | Size |
| --- | --- | --- |
| [`NimBazaar-Setup.exe`](https://github.com/Kamran534/nimbazaar-desktop/releases/latest/download/NimBazaar-Setup.exe) | You want it installed like any other program. **Best for most people** | About 72 MB |
| [`NimBazaar-Portable.exe`](https://github.com/Kamran534/nimbazaar-desktop/releases/latest/download/NimBazaar-Portable.exe) | You want to run it without installing | About 72 MB |

You need 64-bit Windows 10 or 11 and an internet connection. There is no Mac or Linux version to download.

## Install

1. Download `NimBazaar-Setup.exe` and open it.
2. Windows may say **"Windows protected your PC"**, because the app is not signed with a publisher certificate yet. If you
   downloaded it from this page, choose **More info**, then **Run anyway**. You can [check the file](#check-your-download)
   first.
3. Choose a folder, or keep the one suggested, and finish the steps.

**To update**, download the newest installer and run it over the old version. The app does not update itself, but the
marketplace inside it is always the current one.

**To remove it**, open Windows Settings > Apps, find NimBazaar and choose Uninstall. For the portable version, delete the
file.

## What it does

<img src="docs/assets/desktop.png" alt="The NimBazaar app in its own window, with search, buying and selling shortcuts and the latest wanted ads.">

<sub>The ads in the pictures are sample data.</sub>

- Opens the whole marketplace in its own window: wanted ads, bids, chat and wallet.
- Signs in with Google through your normal browser, so you never type your Google password into the app.
- Opens links to other sites in your browser. Only NimBazaar and the JazzCash payment page open inside the app.
- Keeps to one window: opening it again brings the first one forward.
- Tells you when it cannot connect, and tries again when your internet returns.

## Check your download

GitHub shows a SHA-256 code beside each file on the [releases page](https://github.com/Kamran534/nimbazaar-desktop/releases/latest).
To see the code of your copy, run this in PowerShell from the folder you saved it in:

```powershell
Get-FileHash .\NimBazaar-Setup.exe
```

The two codes should be the same (capital letters do not matter). If they differ, delete the file and download it again.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| "Can't reach NimBazaar" | Check your internet, then choose **Try again**. If other sites work, the NimBazaar server is unavailable: try later |
| Google sign-in does not finish | Go back to the app and start again. Each try ends after 3 minutes |
| Nothing happens when you open it | It may be running already: look for it on the taskbar |

Still stuck? [Open an issue](https://github.com/Kamran534/nimbazaar-desktop/issues) with your Windows version and what
you saw. Issues are public, so leave out passwords, phone numbers and payment details.

## Versions

| Version | Date | What changed |
| --- | --- | --- |
| [1.0.5](https://github.com/Kamran534/nimbazaar-desktop/releases/tag/v1.0.5) | 15 October 2026 | Moved to the new NimBazaar server, a page for when there is no connection, and stricter rules for links and permissions |
| [1.0.4](https://github.com/Kamran534/nimbazaar-desktop/releases/tag/v1.0.4) | 23 August 2026 | First public version |
