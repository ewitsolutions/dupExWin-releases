# dupExWin — Duplicate Exterminator for Windows

Official downloads of **dupExWin**, a duplicate file finder for Windows. Scanning is free and unlimited; a one-time license key unlocks deleting from within the program.

Product page, screenshots and licenses: https://apps.ewitsolutions.com/apps/dupexwin-duplicate-exterminator/

## What it does

- **Certain, not "probably"**: files are compared by size and a 256-bit BLAKE3 hash, with optional byte-for-byte verification.
- **Choosing which copy goes**: selection rules by path, name, age or regular expression, for deletion or for protection, whole folders included. Protected files are never selected for deletion.
- **Work while it scans**: duplicate groups appear while the scan is still running and can be reviewed, selected and deleted before it finishes.
- **Adapts to the storage**: SSDs, hard disks, removable drives and network shares are detected up front, and the scan strategy is tuned to each.
- **Right from Explorer**: "Open in dupExWin" in the context menu of folders and files.
- **Long paths**: limited only by Windows (about 32,000 characters), not by the classic 260.
- 23 languages; light and dark themes.

## Download

The current version is the release marked **Latest** under [Releases](https://github.com/ewitsolutions/dupExWin-releases/releases/latest): one setup file, `dupExWin-<version>-setup.exe`.

### Requirements

- 64-bit Windows 10 or Windows 11 (x64).
- Microsoft Visual C++ Redistributable 2015–2022 (x64), already present on most systems. Without it, dupExWin does not start and Windows reports that `VCRUNTIME140.dll` was not found. Download from Microsoft: https://aka.ms/vs/17/release/vc_redist.x64.exe
- No administrator rights: dupExWin installs for the current user.

## Installing

### With the setup

Run `dupExWin-<version>-setup.exe`. It installs to `%LOCALAPPDATA%\Programs\dupExWin` and offers the Explorer entry, which can be switched on or off later in the settings. dupExWin is removed under **Settings → Apps** like any other program.

**The setup is not code-signed yet.** Windows SmartScreen may show "Windows protected your PC" when it starts: choose **More info → Run anyway**. Browsers may also flag the download as uncommon; keep it via the download menu. Compare the file with `SHA256SUMS` first if in doubt (see [SECURITY.md](SECURITY.md)). On Windows 11 with **Smart App Control** turned on, unsigned programs cannot be started at all.

Each release also carries `SHA256SUMS`; how to check a download is in [SECURITY.md](SECURITY.md).

### With Chocolatey

dupExWin is also available in the [Chocolatey Community Repository](https://community.chocolatey.org/packages/dupexwin). In a PowerShell run as administrator:

```powershell
choco install dupexwin
```

Chocolatey installs the Visual C++ Redistributable along with it and checks the SHA-256 of the setup. `choco upgrade dupexwin` updates, `choco uninstall dupexwin` removes it. dupExWin still installs for the current user, i.e. the account that runs the shell.

## Licenses and support

Licenses for dupExWin are separate from those for dupEx for Linux: a license of one does not unlock the other.

Questions and bug reports: [Issues](https://github.com/ewitsolutions/dupExWin-releases/issues).
