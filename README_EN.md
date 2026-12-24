# atlas-a2_ubuntu

[中文](README.md) | **English**

Custom Ubuntu 22.04 images for the **Atlas 200I DK A2** (Ascend 310B), maintained by **SCU Maker's Hardware Group**.

This repository holds release documentation and checksums. The image files themselves are not committed here because GitHub's file-size limits are smaller than the compressed images. See [Image distribution](#image-distribution).

## Images

| Variant | Release | Image base name | Status |
| --- | --- | --- | --- |
| Desktop | 2026-12-24 | `atlas-a2-ubuntu_desktop_2026_12_24` | Available |
| Server | TBD | `atlas-a2-ubuntu_server_<YYYY_MM_DD>` | Planned |

Release files use the `.img.gz` suffix, for example:

`atlas-a2-ubuntu_desktop_2026_12_24.img.gz`

The naming convention is:

`atlas-a2-ubuntu_<variant>_<YYYY_MM_DD>`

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
5. Log in as `SCU_Maker` (or `root`) and change the default credentials immediately.

Detailed notes and the checksum are in [docs/releases/desktop_2026_12_24.md](docs/releases/desktop_2026_12_24.md).

### Security notes

The current desktop image contains a saved Wi-Fi profile from the build environment and default account passwords. Remove the saved Wi-Fi profile and change/reset the account passwords before distributing the image outside your group. The passwords are intentionally not stored in this repository.

## Server image (planned)

A headless server variant is planned. It will use the same Ubuntu/NPU baseline without the desktop environment and follow the naming rule `atlas-a2-ubuntu_server_<YYYY_MM_DD>`. No release date is set yet.

## Image distribution

GitHub's limits are too small for these images:

- Files in Git repositories: 100 MB per file (50 MB warning)
- GitHub Releases: 2 GiB per asset
- Git LFS free quota: too small for this image

The compressed desktop image is about 5.24 GiB (5,621,313,851 bytes), so image binaries are distributed separately. This repository only stores documentation and checksums.

## Repository layout

```text
README.md
README_EN.md
LICENSE
.gitignore
docs/
  releases/
    desktop_2026_12_24.md
  server.md
checksums/
  atlas-a2-ubuntu_desktop_2026_12_24.img.gz.sha256
```

## Contributing and issues

Use the repository's issue tracker for image problems, documentation fixes and the server-edition roadmap. Include the board variant, image name and a short description of the test setup in bug reports.

## Credits

- SCU Maker's Hardware Group
- StrayerSQH and Deepseek
- Huawei Ascend / Atlas 200I DK A2 platform
- Ubuntu and the open-source components included in the image

## License

MIT. See [LICENSE](LICENSE).
