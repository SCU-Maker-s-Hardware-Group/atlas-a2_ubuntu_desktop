<p align="center">
  <img src="docs/images/scu-maker-logo.png" alt="SCU Maker" width="150">
  &nbsp;&nbsp;&nbsp;
  <img src="docs/images/ascend-logo.png" alt="Ascend" width="150">
</p>

# atlas-a2_ubuntu_desktop

**中文** | [English](README_EN.md)

本仓库存放面向 **Atlas 200I DK A2**（Ascend 310B）的定制 Ubuntu 22.04 桌面版镜像，由 **SCU Maker's Hardware Group** 维护。

本仓库仅维护桌面版镜像的发布说明和校验值。由于镜像文件超过 GitHub 的文件大小限制，镜像文件本身不存放在本仓库中，详见[镜像分发](#镜像分发)。

<p align="center">
  <img src="docs/images/desktop.png" alt="SCU-Maker-A2 桌面" width="500">
</p>
<p align="center">SCU-Maker-A2 桌面：GNOME 桌面环境与顶部栏 NPU 温度显示。</p>



## 发布版本

| 发布日期 | 镜像基础名 | 状态 |
| --- | --- | --- |
| 2026-12-24 | `atlas-a2-ubuntu_desktop_2026_12_24` | 已发布 |

发布文件使用 `.img.gz` 后缀，例如：`atlas-a2-ubuntu_desktop_2026_12_24.img.gz`

镜像命名规则：`atlas-a2-ubuntu_desktop_<YYYY_MM_DD>`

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

<p align="center"><img src="docs/images/npu-monitor.png" alt="System Monitor NPU 页面" width="500"></p>

<p align="center">System Monitor 的 NPU 页面：温度、功耗、AI Core、内存和风扇状态。</p>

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
5. 按下方[首次登录](#首次登录)完成登录，并立即修改默认密码。

详细发布说明和校验值见 [docs/releases/desktop_2026_12_24.md](docs/releases/desktop_2026_12_24.md)。

### 首次登录

#### 本地桌面

登录界面会列出用户 `SCU_Maker`，默认密码为 `Makers!`。`root` 账户可通过 SSH 或桌面终端中的 `su -` 使用，默认密码同样是 `Makers!`。

首次登录后请立即修改密码：

- 桌面用户：在终端执行 `passwd`
- root：在终端执行 `su -` 后运行 `passwd`，或通过 SSH 登录 root 后运行 `passwd`

`SCU_Maker` 没有通用 sudo 权限，系统管理请使用 root。

<p align="center"><img src="docs/images/login-screen.png" alt="用户名登录界面" width="500"></p>

<p align="center">用户名登录界面：用户列表包含 SCU_Maker。</p>

#### 通过 SSH 登录（推荐使用 USB 网口）

板端 `usb0` 的地址固定为 `192.168.0.2/24`。主机端的 USB-RNDIS 网卡需要配置为同一网段的地址，例如 `192.168.0.101/24`（测试环境使用的地址）或 `192.168.0.1/24`。

Windows：

1. 使用支持数据传输的 USB 线连接板卡和电脑。
2. 打开“网络连接”（`ncpa.cpl`），找到 `USB RNDIS6 适配器`。
3. 打开属性 → Internet 协议版本 4 → 使用下面的 IP 地址：
   - IP 地址：`192.168.0.101`（或 `192.168.0.1`）
   - 子网掩码：`255.255.255.0`
   - 默认网关和 DNS：留空
4. 在 PowerShell 或 CMD 中运行：

   ```powershell
   ssh root@192.168.0.2
   ```

   首次连接会询问是否信任主机密钥，输入 `yes`；默认密码为 `Makers!`。Windows 10/11 通常自带 OpenSSH 客户端，如 `ssh` 命令不可用，可在“设置 → 应用 → 可选功能”中安装 OpenSSH 客户端。

也可以使用普通桌面用户：

```bash
ssh SCU_Maker@192.168.0.2
```

Linux / macOS：

```bash
sudo ip addr add 192.168.0.1/24 dev <usb-net-interface>
ssh root@192.168.0.2
```

macOS 也可以在系统网络设置中给 USB 网卡手动配置 `192.168.0.1` 和子网掩码 `255.255.255.0`。

<p align="center"><img src="docs/images/ssh-login.png" alt="SSH 登录 Logo" width="500"></p>

<p align="center">SSH 登录时的 SCU Maker Logo、Ascend-devkit 横幅和欢迎信息。</p>

#### Wi-Fi SSH（可选）

如果已经在桌面连接 Wi-Fi，可在板端终端执行 `hostname -I` 查看板卡 IP，然后从同一 Wi-Fi 网络的主机执行：

```bash
ssh root@<board-ip>
```

镜像中包含构建环境保存的 Wi-Fi 配置，在共享镜像前请先删除。

> 默认凭据仅用于首次登录，请立即修改。

### 安全提示

当前桌面版镜像包含构建环境保存的 Wi-Fi 配置和默认账户密码。若要向组外分发镜像，请先删除已保存的 Wi-Fi 配置并修改/重置账户密码。本仓库仅在首次登录说明中记录默认凭据，请务必在登录后立即修改。

## 镜像分发

GitHub 的限制不足以存放该镜像：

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

## 贡献与问题反馈

使用仓库的 Issue 跟踪器反馈镜像问题、文档修正和功能建议。提交问题时请附上开发板型号、镜像名称和测试环境简介。

## 致谢

- SCU Maker's Hardware Group
- StrayerSQH 和 Deepseek
- 华为昇腾 / Atlas 200I DK A2 平台
- Ubuntu 以及镜像中包含的开源组件

## 许可证

MIT。详见 [LICENSE](LICENSE)。
