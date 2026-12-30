# Inspectarr releases

Download Inspectarr for **Windows, Debian, Ubuntu and other Linux desktops** here.
This repository contains release packages, checksums and documentation only. There is no source code here.

[Get the latest release](https://github.com/GoblinRules/inspectarr-releases/releases/latest)

## New in 1.6.13

Manage Deluge downloads from your desktop or paired phone. Open Deluge Web and connect to your daemon,
then go to **Settings → Connections → Deluge** in the Inspectarr desktop app. Enter the Web UI address
and password, choose **Test connection**, then **Save**. You can keep qBittorrent connected too.

Open **Deluge** to add a magnet link or torrent file, filter downloads and check progress.
You can pause, resume, recheck or remove torrents. Removing a torrent keeps your files by default.

## Windows

Download **Inspectarr-Setup-1.6.13.exe**, quit Inspectarr from its tray menu, then run the installer.
For an existing installation in `C:\Program Files\Inspectarr`, choose **Anyone who uses this computer**.
Keep the same installation folder and scope. Connections and preferences are retained.

Installed copies from 1.6.7 can use **Settings → About → Download and install**, then **Restart and update**.
Windows may ask for administrator permission once. Nothing is downloaded automatically.

## Linux

Linux packages are for **64-bit Intel/AMD desktops (x64/amd64)**. ARM/Raspberry Pi and 32-bit builds are not included.
Inspectarr needs a logged-in graphical desktop; this is not a headless server package.

### Debian and Ubuntu

Download **inspectarr_1.6.13_amd64.deb**, then run this in the download folder:

```bash
sudo apt install ./inspectarr_1.6.13_amd64.deb
```

Open **Inspectarr** from your applications menu, or run `inspectarr` as your normal user.
The installer adds the menu entry, icon and required libraries. Recent Ubuntu versions also receive
the AppArmor profile needed for Chromium's sandbox.

To update, close Inspectarr and install the newer `.deb` the same way. **Settings → About** links to the download.
There is no apt repository, so `apt upgrade` alone does not fetch new Inspectarr releases.
To remove the application: `sudo apt remove inspectarr`. Settings are retained.

### AppImage for other Linux desktops

Download **Inspectarr-1.6.13-x86_64.AppImage** into a folder you own:

```bash
chmod +x Inspectarr-1.6.13-x86_64.AppImage
./Inspectarr-1.6.13-x86_64.AppImage
```

It needs FUSE 2 (`libfuse2` on Debian 12/Ubuntu 22.04, `libfuse2t64` on newer distributions)
and working unprivileged user namespaces. On Ubuntu 24.04 or a hardened desktop, choose the `.deb`
if the AppImage cannot start. Do not run the app with `sudo` or `--no-sandbox`.

A writable AppImage supports **Settings → About → Download and install**, then **Restart and update**.
You can also close the app, replace its file and make the new one executable. No menu shortcut is installed automatically.

### Background work and settings

On Linux, **closing the window quits Inspectarr**. **Minimise** to keep scans and optional phone access running.
The tray is optional. Keep the computer awake and the desktop session logged in.

Settings are in `${XDG_CONFIG_HOME:-$HOME/.config}/Inspectarr/`; the log is `~/inspectarr-debug.log`.
A new installation starts without connections. Set up your services in Settings; they may run on another computer or NAS.
Phone access is off by default. Enable it under **Settings → Web access**, read the warning and pair using the QR code.
Tailscale HTTPS needs the Linux Tailscale client installed and signed in. No router port forwarding is required.

### Compatibility checks

Debian 12/13 package installation, removal and shared-library dependencies are checked in containers.
Ubuntu 22.04/24.04 packaged desktop startup and basic navigation are checked under Xvfb;
AppImage startup is checked on Ubuntu 22.04. Native Wayland/GPU behaviour, physical tray menus,
real phones and Tailscale have not been verified by those automated checks.
Mint, Pop!_OS, Fedora and other distributions have not been separately tested.

## Check a download

Each release includes **SHA256SUMS.txt**. Compare your file's hash with its matching line:

```powershell
Get-FileHash .\Inspectarr-Setup-1.6.13.exe -Algorithm SHA256
```

On Linux:

```bash
sha256sum inspectarr_1.6.13_amd64.deb
```

Downloads and update checks are public; no GitHub account is needed.
