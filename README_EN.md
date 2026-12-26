<p align="center">
  <img src="docs/images/scu-maker-logo.png" alt="SCU Maker" width="150">
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/images/ascend-logo.png" alt="Ascend" width="150">
</p>

# atlas-a2_ubuntu_desktop

[中文](README.md) | **English**

This repository hosts custom Ubuntu 22.04 desktop images for the **Atlas 200I DK A2** (Ascend 310B), maintained by **SCU Maker's Hardware Group**. It only maintains release notes and checksums for the desktop image. Because image files exceed GitHub's file-size limits, the images themselves are not stored in this repository. See [Image distribution](#image-distribution).

<p align="center">
  <img src="docs/images/desktop.png" alt="SCU-Maker-A2 desktop" width="500">
</p>
<p align="center">SCU-Maker-A2 desktop: the GNOME desktop environment and the top-bar NPU temperature display.</p>

**At the current stage, the overall performance of this system (hardware + software) is approximately comparable to that of a Raspberry Pi 4B, with strong usability.**

## Releases

| Release | Image base name | Status |
| --- | --- | --- |
| 2026-12-24 | `atlas-a2-ubuntu_desktop_2026_12_24` | Released |

Release files all use the `.img.gz` suffix, for example: `atlas-a2-ubuntu_desktop_2026_12_24.img.gz`

The image naming rule is: `atlas-a2-ubuntu_desktop_<YYYY_MM_DD>`

## Desktop image - 2026-12-24

An Ubuntu 22.04 desktop image for the Atlas 200I DK A2, preloaded with the Ascend NPU software stack and SCU Maker customizations designed for ease of use.

### Included

- Ubuntu 22.04 LTS, kernel `5.10.0+`, CANN `7.0.RC1` and the drivers required by the Ascend NPU runtime
- GNOME desktop
- A System Monitor source customization that adds an NPU status page
- Top-bar indicators for CPU load, memory usage, NPU temperature and current network speed to help users track system status at a glance (click to customize)
- A YOLOv5n NPU demo at `/home/SCU_Maker/yolo_example` to show NPU operation visually
- Intel 8265 Wi-Fi support (2.4 GHz/5 GHz) via compiled `iwlwifi` / `iwlmvm` modules and firmware
- CH340/CH341 USB-serial support
- SCU Maker login logo, Ascend-devkit banner and welcome message (an Easter egg)
- Build dependencies, package caches and temporary logs cleaned up for a lean system (suggestions welcome)

<p align="center"><img src="docs/images/npu-monitor.png" alt="System Monitor NPU page" width="500"></p>

<p align="center">The System Monitor NPU page: temperature, power, AI Core, memory and fan status.</p>

### Requirements

- Atlas 200I DK A2 (Ascend 310B)
- microSD card: 32 GB minimum, 64 GB or larger recommended
- Display, keyboard and mouse for desktop use, or SSH access
- (Optional) Intel 8265HUW Wi-Fi card

### Flash and first boot

1. Verify the image:
   ```bash
   sha256sum -c atlas-a2-ubuntu_desktop_2026_12_24.img.gz.sha256
   ```
2. Decompress: `gzip -dk atlas-a2-ubuntu_desktop_2026_12_24.img.gz`
3. Use balenaEtcher or Rufus to write the resulting `.img` to the microSD card. Check the target device before writing.
4. Insert the card into the Atlas 200I DK A2 and boot.
5. Follow [First login](#first-login) below and change the default credentials immediately.

Detailed release notes and checksums are in [docs/releases/desktop_2026_12_24_EN.md](docs/releases/desktop_2026_12_24_EN.md) or the [Chinese version](docs/releases/desktop_2026_12_24.md).

### First login

#### Local desktop

The login screen lists the user `SCU_Maker`; the default password is `Makers!`. The `root` account is available over SSH or through `su -` in a desktop terminal and also uses the default password `Makers!`. **Change the passwords immediately after the first login!**

<p align="center"><img src="docs/images/login-screen.png" alt="Username login screen" width="500"></p>

<p align="center">Username login screen: the user list contains SCU_Maker.</p>

#### SSH over USB Ethernet (recommended)

The board's usb0 interface has the fixed address 192.168.0.2/24. The host's USB-RNDIS adapter needs an address in the same subnet, such as 192.168.0.101/24 (the address used in the project's test environment during development) or 192.168.0.1/24.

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

On macOS, you can also set the USB Ethernet interface manually to `192.168.0.1` with subnet mask `255.255.255.0` in Network settings. After a successful login, you will see:

<p align="center"><img src="docs/images/ssh-login.png" alt="SSH login logo" width="500"></p>
<p align="center">The SCU Maker logo, Ascend-devkit banner and welcome text shown on SSH login.</p>

#### SSH over Wi-Fi (optional)

If Wi-Fi is already connected in the desktop, run `hostname -I` in a board terminal to get the board IP, then from a host on the same Wi-Fi network run:

```bash
ssh root@<board-ip>
```

## Image distribution

GitHub's limits are insufficient for this image:

- Files in Git repositories: 100 MB per file (50 MB warning)
- GitHub Releases: 2 GiB per asset

The compressed desktop image is approximately 5.24 GiB (5,621,313,851 bytes). **The image is provided for learning and exchange purposes only, not for commercial use, and is not distributed through public networks. To obtain the image, please bring valid student identification to the SCU Maker venue and contact us.**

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
    desktop_2026_12_24_EN.md
checksums/
  atlas-a2-ubuntu_desktop_2026_12_24.img.gz.sha256
```

## Notes
- `SCU_Maker` does not have general sudo privileges; use `root` for system administration.

## Contributing and issues

Use the repository's issue tracker for image problems, documentation fixes and feature suggestions. Include the board variant, image name and a short description of the test setup in bug reports.

## Credits

- SCU Maker's Hardware Group
- StrayerSQH and Deepseek
- Huawei Ascend / Atlas 200I DK A2 platform
- Ubuntu and the open-source components included in the image

## License

MIT. See [LICENSE](LICENSE).
