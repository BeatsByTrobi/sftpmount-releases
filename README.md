# sftpmount releases

Release binaries of **sftpmount**, which mounts SFTP servers as Windows drive letters.

Download `sftpmount.exe` from the [latest release](../../releases/latest).
You need [WinFsp](https://winfsp.dev) (`winget install WinFsp.WinFsp`).

sftpmount updates itself from this page. It checks at startup and every 6 hours,
and a new version takes effect the next time you start it. To update right away,
run `sftpmount update`. To turn automatic updates off, set `SFTPMOUNT_NO_UPDATE=1`.
