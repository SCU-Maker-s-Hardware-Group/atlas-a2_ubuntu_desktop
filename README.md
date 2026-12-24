# atlas-a2_ubuntu

**中文** | [English](README_EN.md)

面向 **Atlas 200I DK A2**（Ascend 310B）的定制 Ubuntu 22.04 镜像，由 **SCU Maker's Hardware Group** 维护。

本仓库用于保存发布说明和校验值。由于镜像文件超过 GitHub 的文件大小限制，镜像文件本身不存放在本仓库中，详见[镜像分发](#镜像分发)。

## 镜像

| 变体 | 发布日期 | 镜像基础名 | 状态 |
| --- | --- | --- | --- |
| 桌面版 | 2026-12-24 | `atlas-a2-ubuntu_desktop_2026_12_24` | 已发布 |
| 服务器版 | 待定 | `atlas-a2-ubuntu_server_<YYYY_MM_DD>` | 计划中 |

发布文件使用 `.img.gz` 后缀，例如：

`atlas-a2-ubuntu_desktop_2026_12_24.img.gz`

镜像命名规则：

`atlas-a2-ubuntu_<variant>_<YYYY_MM_DD>`

## 桌面版镜像 - 2026-12-24

面向 Atlas 200I DK A2 的 Ubuntu 22.04 桌面镜像，预装昇腾 NPU 软件栈和 SCU Maker 定制内容。

### 包含内容

- Ubuntu 22.04 LTS，内核 `5.10.0+`，CANN `7.0.RC1` 和昇腾 NPU 运行时
- GNOME 桌面，包含 System Monitor NPU 页面和顶部栏 NPU 温度显示
- 位于 `/home/SCU_Maker/yolo_example` 的 YOLOv5n NPU 示例
- Intel 8265 Wi-Fi 支持（编译的 `iwlwifi` / `iwlmvm` 模块及固件）
- CH340/CH341 USB 串口支持，包括 CH340C
- 主机名 `SCU-Maker-A2`
- SCU Maker 登录 Logo、Ascend-devkit 横幅和欢迎信息
- 已清理构建依赖、软件包缓存和临时日志

### 硬件要求

- Atlas 200I DK A2（Ascend 310B）
- microSD 卡：最小 32 GB，推荐 64 GB 或更大
- 桌面使用需要显示器、键盘和鼠标，或通过 SSH 访问

### 写入与首次启动

1. 校验镜像：
   ```bash
   sha256sum -c atlas-a2-ubuntu_desktop_2026_12_24.img.gz.sha256
   ```
2. 解压：`gzip -dk atlas-a2-ubuntu_desktop_2026_12_24.img.gz`
3. 使用 balenaEtcher、Rufus 或 `dd` 将得到的 `.img` 写入 microSD 卡。写入前确认目标设备正确。
4. 将卡插入 Atlas 200I DK A2 并启动。
5. 使用 `SCU_Maker`（或 `root`）登录，并立即修改默认密码。

详细发布说明和校验值见 [docs/releases/desktop_2026_12_24.md](docs/releases/desktop_2026_12_24.md)。

### 安全提示

当前桌面版镜像包含构建环境保存的 Wi-Fi 配置和默认账户密码。若要向组外分发镜像，请先删除已保存的 Wi-Fi 配置并修改/重置账户密码。本仓库不会保存这些密码。

## 服务器版镜像（计划中）

计划推出无桌面环境的服务器版镜像，沿用相同的 Ubuntu/NPU 基础环境，不使用桌面环境，并遵循 `atlas-a2-ubuntu_server_<YYYY_MM_DD>` 的命名规则。暂未确定发布日期。

## 镜像分发

GitHub 的限制不足以存放这些镜像：

- Git 仓库中的单个文件：100 MB（50 MB 警告）
- GitHub Releases：单个附件 2 GiB
- Git LFS 免费额度：不足以保存该镜像

桌面版镜像压缩后约为 5.24 GiB（5,621,313,851 字节），因此镜像文件单独分发。本仓库只保存文档和校验值。

## 仓库结构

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

## 贡献与问题反馈

使用仓库的 Issue 跟踪器反馈镜像问题、文档修正和服务器版路线图。提交问题时请附上开发板型号、镜像名称和测试环境简介。

## 致谢

- SCU Maker's Hardware Group
- StrayerSQH 和 Deepseek
- 华为昇腾 / Atlas 200I DK A2 平台
- Ubuntu 以及镜像中包含的开源组件

## 许可证

MIT。详见 [LICENSE](LICENSE)。
