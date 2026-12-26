<p align="center">
  <img src="docs/images/scu-maker-logo.png" alt="SCU Maker" width="500">
  &nbsp;&nbsp;&nbsp;
  <img src="docs/images/ascend-logo.png" alt="Ascend" width="500">
</p>

# atlas-a2_ubuntu_desktop

[中文](README.md) | **English**

Custom Ubuntu 22.04 desktop images for the **Atlas 200I DK A2** (Ascend 310B), maintained by **SCU Maker's Hardware Group**.

This repository maintains release documentation and checksums for the desktop image. The image file itself is not committed here because GitHub's file-size limits are smaller than the compressed image. See [Image distribution](#image-distribution).

<p align="center"><img src="docs/images/desktop.png" alt="SCU-Maker-A2 desktop" width="500"></p>

<p align="center">SCU-Maker-A2 desktop: the GNOME desktop and the top-bar NPU temperature indicator.</p>

## Releases

| Release | Image base name | Status |
| --- | --- | --- |
| 2026-12-24 | `atlas-a2-ubuntu_desktop_2026_12_24` | Available |

Release files use the `.img.gz` suffix, for example:

`atlas-a2-ubuntu_desktop_2026_12_24.img.gz`

The naming convention is:

`atlas-a2-ubuntu_desktop_<YYYY_MM_DD>`

## Desktop image - 2026-12-24

A desktop Ubuntu 22.04 image for the Atlas 200I DK A2 with the Ascend NPU stack and SCU Maker customizations preloaded.

### Included

- Ubuntu 22.04 LTS, kernel `5.10.0+`, CANN `7.0.RC1` and the Ascend NPU runtime
- GNOME desktop with a System Monitor NPU page and a top-bar NPU temperature indicator
- YOLOv5n NPU demo at `/home/SCU_Maker/yolo_example`
- Intel 8265 Wi-Fi support (compiled `iwlwifi` / `iwlmvm` modules and firmware)
- CH340/CH341 USB-serial support, including CH340C
- Hostname `SCU-Maker-A2`
- SCU Maker login logo, Ascend-devkit banner and welcome message
- Build dependencies, package caches and temporary logs removed

<p align="center"><img src="docs/images/npu-monitor.png" alt="System Monitor NPU page" width="500"></p>

<p align="center">The System Monitor NPU page: temperature, power, AI Core, memory and fan status.</p>

### Requirements

- Atlas 200I DK A2 (Ascend 310B)
- microSD card: 32 GB minimum, 64 GB or larger recommended
- Display, keyboard and mouse for desktop use, or SSH access

### Flash and first boot

1. Verify the image:
   ```bash
   sha256sum -c atlas-a2-ubuntu_desktop_2026_12_24.img.gz.sha256
   ```
2. Decompress: `gzip -dk atlas-a2-ubuntu_desktop_2026_12_24.img.gz`
3. Write the resulting `.img` to the microSD card with balenaEtcher, Rufus, or `dd`. Check the target device before writing.
4. Insert the card into the Atlas 200I DK A2 and boot.
5. Follow [First login](#first-login) below and change the default credentials immediately.

Detailed notes and the checksum are in [docs/releases/desktop_2026_12_24.md](docs/releases/desktop_2026_12_24.md).

### First login

#### Local desktop

The login screen lists the user `SCU_Maker`; the default password is `Makers!`. The `root` account is available over SSH or through `su -` in a desktop terminal and also uses `Makers!` by default.

Change both passwords immediately after the first login:

- Desktop user: run `passwd` in a terminal.
- Root: run `su -` and then `passwd`, or log in as root over SSH and run `passwd`.

`SCU_Maker` does not have general sudo privileges; use `root` for system administration.

<p align="center"><img src="docs/images/login-screen.png" alt="Username login screen" width="500"></p>

<p align="center">Username login screen showing SCU_Maker.</p>

#### SSH over USB Ethernet (recommended)

The board's `usb0` interface has the fixed address `192.168.0.2/24`. The host's USB-RNDIS adapter needs an address in the same subnet, such as `192.168.0.101/24` (used in testing) or `192.168.0.1/24`.

Windows:

1. Connect the board to the computer with a data-capable USB cable.
2. Open "Network Connections" (`ncpa.cpl`) and find the `USB RNDIS6 Adapter`.
3. Open Properties -> Internet Protocol Version 4 -> Use the following IP address:
   - IP address: `192.168.0.101` (or `192.168.0.1`)
   - Subnet mask: `255.255.255.0`
   - Default gateway and DNS: leave blank
4. Open PowerShell or CMD and run:

   ```powershell
   ssh root@192.168.0.2
   ```

   On the first connection, accept the host key; the default password is `Makers!`. Windows 10/11 usually includes an OpenSSH client; if `ssh` is not available, install "OpenSSH Client" from Settings -> Apps -> Optional features.

You can also log in as the desktop user:

```bash
ssh SCU_Maker@192.168.0.2
```

Linux / macOS:

```bash
sudo ip addr add 192.168.0.1/24 dev <usb-net-interface>
ssh root@192.168.0.2
```

On macOS, you can also set the USB Ethernet interface manually to `192.168.0.1` with subnet mask `255.255.255.0` in Network settings.

<p align="center"><img src="docs/images/ssh-login.png" alt="SSH login logo" width="500"></p>

<p align="center">The SCU Maker logo, Ascend-devkit banner and welcome text shown on SSH login.</p>

#### SSH over Wi-Fi (optional)

If Wi-Fi is already connected in the desktop, run `hostname -I` in a board terminal to get the board IP, then from a host on the same Wi-Fi network run:

```bash
ssh root@<board-ip>
```

The image contains Wi-Fi profiles from the build environment. Remove them before sharing the image.

> The default credentials are documented for first login only. Change them immediately.

### Security notes

The current desktop image contains a saved Wi-Fi profile from the build environment and default account passwords. Remove the saved Wi-Fi profile and change/reset the account passwords before distributing the image outside your group. This repository documents the default credentials only for first login; change them immediately after logging in.

## Image distribution

GitHub's limits are too small for this image:

- Files in Git repositories: 100 MB per file (50 MB warning)
- GitHub Releases: 2 GiB per asset
- Git LFS free quota: too small for this image

The compressed desktop image is about 5.24 GiB (5,621,313,851 bytes), so the image binary is distributed separately. This repository only stores documentation and checksums.

## Repository layout

```text
README.md
README_EN.md
LICENSE
.gitignore
docs/
  images/
    ascend-logo.png
    desktop.png
    login-screen.png
    npu-monitor.png
    scu-maker-logo.png
    ssh-login.png
  releases/
    desktop_2026_12_24.md
checksums/
  atlas-a2-ubuntu_desktop_2026_12_24.img.gz.sha256
```

## Contributing and issues

Use the repository's issue tracker for image problems, documentation fixes and feature requests. Include the board variant, image name and a short description of the test setup in bug reports.

## Credits

- SCU Maker's Hardware Group
- StrayerSQH and Deepseek
- Huawei Ascend / Atlas 200I DK A2 platform
- Ubuntu and the open-source components included in the image

## License

MIT. See [LICENSE](LICENSE).
