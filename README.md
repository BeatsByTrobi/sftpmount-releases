<div align="center">

# ⛁ Driveway

**Mount SFTP servers as real Windows drive letters, from a fast terminal UI.**

[![Latest release](https://img.shields.io/github/v/release/BeatsByTrobi/sftpmount-releases?label=release&color=8B5CF6)](../../releases/latest)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-8B5CF6)
[![Downloads](https://img.shields.io/github/downloads/BeatsByTrobi/sftpmount-releases/total?color=22D3EE)](../../releases)

**[⬇ Download DrivewaySetup.exe](../../releases/latest/download/DrivewaySetup.exe)**

</div>

---

Driveway connects to any SSH/SFTP server and mounts it as a drive such as `Z:\`. The remote files
appear in File Explorer and in every Windows program, just like a local disk.

This repository hosts the official release builds. Each release is built and checksummed by
[the release workflow](.github/workflows/release.yml).

## Install

1. Download **[DrivewaySetup.exe](../../releases/latest/download/DrivewaySetup.exe)** and run it.
   No admin rights are needed.
2. The installer adds Driveway to the Start menu and, if you choose, puts the `driveway` command
   on your PATH and opens `sftp://` links with Driveway.
3. If [WinFsp](https://winfsp.dev) (the file system driver Driveway uses) is missing, the installer
   downloads and installs it. Windows asks for admin rights for that one step.

Prefer no installer? Download `driveway.exe` from the [latest release](../../releases/latest) and
run it from anywhere. Install WinFsp yourself with `winget install WinFsp.WinFsp`.

## Use

Start **Driveway** from the Start menu, press <kbd>n</kbd> to add a server and <kbd>Enter</kbd> to
mount it. Or use the command line:

```powershell
driveway add deploy@web01.example.com --name production --drive P
driveway mount production
driveway list
driveway unmount production
```

Run `driveway help` for every command.

## Updates

Driveway updates itself: it checks at startup and every 6 hours, verifies the SHA-256 checksum, and
installs the new version for the next start. Press <kbd>U</kbd> in Driveway or run `driveway update`
to update right away. To turn automatic updates off, set `DRIVEWAY_NO_UPDATE=1`.

## Release files

| File | What it is |
|---|---|
| `DrivewaySetup.exe` | Installer, for new installs |
| `driveway.exe` | The app on its own; installed copies update from this file |
| `sftpmount.exe` | The same file as `driveway.exe`, for copies from before the rename to Driveway |
| `checksums.txt` | SHA-256 checksums of the files above |

## Uninstall

Use *Settings › Apps › Installed apps › Driveway › Uninstall*. Your saved connections stay in
`%APPDATA%\Driveway`; delete that folder to remove them too.

## License

Driveway is released under the MIT License.
