# Desktop image - 2026-12-24

[中文](desktop_2026_12_24.md) | **English**

- **Image name:** `atlas-a2-ubuntu_desktop_2026_12_24`
- **Artifact:** `atlas-a2-ubuntu_desktop_2026_12_24.img.gz`
- **Platform:** Atlas 200I DK A2 (Ascend 310B)
- **Base:** Ubuntu 22.04 LTS / Linux `5.10.0+` / CANN `7.0.RC1` / NPU driver `23.0.rc2`
- **Release date:** 2026-12-24

## Artifact details

- Raw image: 30,031,216,640 bytes (27.97 GiB)
- Compressed image: 5,621,313,851 bytes (5.24 GiB)
- SHA-256: `6354168498a9b8382d67f08429ce8da06241da2f777b7382e8d5c0202fd7fbb5`
- Checksum file: [atlas-a2-ubuntu_desktop_2026_12_24.img.gz.sha256](../../checksums/atlas-a2-ubuntu_desktop_2026_12_24.img.gz.sha256)

The image is not stored in this repository. See [Image distribution](../../README_EN.md#image-distribution).

## What's included

- Ubuntu 22.04 LTS desktop environment
- Ascend NPU runtime and required drivers
- GNOME desktop
- A System Monitor source customization that adds an NPU status page
- Top-bar indicators for CPU load, memory usage, NPU temperature and current network speed (click to customize)
- YOLOv5n NPU demo at `/home/SCU_Maker/yolo_example`
- Intel 8265 Wi-Fi support (2.4 GHz/5 GHz) via compiled `iwlwifi` / `iwlmvm` modules and firmware
- CH340/CH341 USB-serial support
- Custom hostname `SCU-Maker-A2`
- SCU Maker login logo, Ascend-devkit banner and welcome message
- Build dependencies, package caches and temporary logs removed for a lean system