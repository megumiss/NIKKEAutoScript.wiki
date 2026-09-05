## 使用 NKAS - 安卓真机

<div style="border:2px solid #e5484d; background:rgba(229,72,77,.10); border-radius:10px; padding:16px 20px; margin:18px 0;">
<p style="margin:0 0 8px; font-weight:700; color:#e5484d; font-size:16px;">⚠️ 风险提示（必读）</p>
<ul style="margin:0; padding-left:22px; line-height:1.8;">
<li><b>不开启虚拟屏幕模式会修改真机系统分辨率，可能导致各种问题</b></li>
</ul>
</div>

本文档适用于**不 root 的安卓真机**。真机方案分两种：

- **PC 运行 NKAS + 安卓真机运行游戏**（推荐）
- **安卓真机运行 NKAS + 安卓真机运行游戏**

---

# NKAS Mobile APK（安卓端运行 NKAS）

NKAS Mobile 用于在安卓真机上准备 Termux 环境、安装 NKAS，并打开本机 Web UI。APK 当前不放在 GitHub Releases，**请在项目 QQ 群（823265807）内下载**。

## 使用前准备

1. Android 11 或更高版本，且设备为 ARM64 架构。
2. 从 [Termux 官方 GitHub Releases](https://github.com/termux/termux-app/releases) 安装 Termux；不要使用 Google Play 版本。
3. 手机与网络保持正常连接。初始化下载项目和容器时，请保持 NKAS Mobile 在前台，不要锁屏或切换到会限制后台的应用。
4. 在系统设置中允许 NKAS Mobile 和 Termux 自启动、关联启动及后台运行，并将电池策略设为“不限制”（不同品牌名称可能不同）。
5. 在开发者选项中打开 **无线调试**。APK 会优先通过 mDNS 自动发现本机无线调试地址；无线调试端口可能在关闭后重新开启时变化。

## 安装与初始化

1. 安装群内的 NKAS Mobile APK，打开后按页面完成项目授权。
2. 进入侧边栏的「初始化」。上半部分是**环境准备**：Termux、外部命令权限、Termux 外部应用开关和无线调试必须全部完成。
3. 如果页面显示 Termux 外部应用开关未完成，请在 Termux 中执行页面提供的命令，然后完全退出并重新打开 Termux，再回到 NKAS Mobile 点击重新检查。命令支持页面上的「复制命令」按钮，不需要手敲。
4. 环境准备完成后，点击下方的「开始安装」。下半部分会依次执行 Termux 工具、NKAS 源码、项目配置、容器和容器服务安装；每一步的日志可展开查看。
5. 初始化过程中请保持 NKAS Mobile 在前台并确保网络稳定。失败后点击「重试安装」即可从实际产物检查结果继续，不需要清除数据或重新安装 APK。
6. 完成后点击「打开 NKAS UI」，在 Web UI 中配置实例并启动任务。APK 不会自动启动 NIKKE 游戏。

## Serial 自动填充

初始化会从无线调试 mDNS 服务中发现本机地址，并将结果写入 `config/nkas.json` 的 `Emulator.Emulator.Serial`。

- Serial 为 `auto` 时，重新检查会尝试自动填入当前有效的 `IP:端口`，例如 `192.168.31.67:41437`。
- 如果已经手动填写了具体 Serial，检查时不会覆盖该值。
- 无线调试端口变化后，可重新打开初始化页面并点击重新检查；如果仍未发现设备，也可以在 NKAS Web UI 的模拟器设置中手动填写手机当前显示的 `IP:端口`。

## 常见问题

- **一直显示正在请求 Termux**：确认 Termux 已完全重启，并在 Termux 配置中设置 `allow-external-apps=true`；同时检查 NKAS Mobile 的外部命令权限。
- **无线调试未检测到**：确认手机和网络正常、无线调试开关已打开；端口以系统无线调试页面当前显示的值为准，不能固定使用 `5555`。
- **服务尚未就绪**：展开当前运行或失败步骤查看日志，保持应用前台等待下载完成；不要连续快速点击安装按钮。

---

# PC 运行 NKAS + 安卓真机运行游戏

原理：NKAS 跑在 PC 上，通过 adb（USB 或无线调试）连接手机，截图与控制全部由 adb 通道完成。

## 一、打开开发者选项

1. 进入手机 **设置 → 关于手机**。
2. 连续点击 **版本号** 7 次左右，直到提示"已开启开发者模式"。

## 二、打开 USB 调试 / 无线调试

进入 **开发者选项**，打开调试开关。真机有三种连接方式，按需选择其一：

> 💡 下文中的 adb 命令统一在 **NKAS 控制台**中执行：侧边栏 **系统 → 控制台**。控制台默认关闭，需先在 **部署** 页打开「启用 Web 控制台」开关。

### 方式一：无线调试（Android 11+，推荐）

1. 打开 **无线调试** 开关。
2. 点进无线调试详情页，查看 **IP 地址和端口**（如 `192.168.1.65:39165`）。
3. 在 NKAS 的 Serial 中填入该 `IP:端口`，NKAS 会自动执行 `adb connect` 连接。

> ⚠️ **无线调试的端口是随机的**：每次关闭再打开无线调试，端口都会变。如果连不上，先核对手机上的当前端口。

### 方式二：USB 调试（有线连接）

1. 用 USB 数据线将手机连接到 PC。
2. 打开 **USB 调试** 开关。
3. 手机弹出"允许 USB 调试吗"时，勾选 **一律允许** 后确认。
4. 在 NKAS 控制台执行以下命令验证连接：
   ```bash
   adb devices
   ```
   列表中能看到设备且状态为 `device` 即成功，例如：
   ```bash
   List of devices attached
   0123456789ABCDEF   device
   ```
   如果状态是 `unauthorized`，说明手机上的授权弹窗还没确认；`offline` 则重插数据线或换一根线试试。
5. 在 NKAS 的 Serial 中填入 `adb devices` 显示的序列号（上例中的 `0123456789ABCDEF`）。

### 方式三：USB 调试，adb tcpip 开启无线运行

部分旧版本手机（Android 10 及以下）的开发者选项里没有 **无线调试**，可以用 `adb tcpip` 命令把 adbd 切换到 TCP 模式实现无线运行；端口固定为 `5555`，不受随机端口影响：

1. 先按**方式二**用 USB 数据线连接好手机，并在控制台执行 `adb devices` 确认能识别。
2. 在控制台执行，将 adbd 切换到 TCP 模式：
   ```bash
   adb tcpip 5555
   ```
   输出 `restarting in TCP mode port: 5555` 即成功。
3. 拔掉 USB 数据线。手机和 PC 需处于**同一个局域网（同一 WiFi）**。
4. 查询手机的局域网 IP：手机 **设置 → WLAN → 点击当前连接的 WiFi** 查看 IP 地址（如 `192.168.1.65`）。
5. 在控制台连接手机：
   ```bash
   adb connect 192.168.1.65:5555
   ```
   输出 `connected to 192.168.1.65:5555` 即成功。
6. 再次在控制台执行 `adb devices` 确认，列表中应出现 `192.168.1.65:5555   device`。
7. 在 NKAS 的 Serial 中填入 `192.168.1.65:5555`（IP 按你手机的实际情况填）。

> ⚠️ **tcpip 模式重启手机后失效**：需要重新用 USB 连接手机并再次执行 `adb tcpip 5555`。
>
> ⚠️ 无线连接要求手机和 PC 在**同一个局域网**内；连不上时先确认手机 IP 是否变化、WiFi 是否同一网络。

## 三、配置 NKAS / 游戏

侧边栏进入 **实例 → NKAS（⚙️）→ NKAS设置**，**客户端设置**分组：

| 设置项   | 真机怎么填              |
| ----- | ------------------ |
| 客户端平台 | **ADB (模拟器/真机)**   |

侧边栏进入 **实例 → NKAS（⚙️）→ 模拟器**，**ADB 设置**分组：

| 设置项    | 真机怎么填                                                        |
| ------ | ------------------------------------------------------------ |
| Serial | 方式一：无线调试页的 `IP:端口`；方式二：USB 序列号；方式三：`adb connect` 的 `IP:5555` |
| 截图方案   | **ADB**                                                      |
| 控制方案   | **MaaTouch**（推荐）/ uiautomator2（需要安装uiautomator2）             |

**真机设置**分组：

- **启用真机模式**：打开。
- **在虚拟屏幕运行游戏**：推荐优先使用，见「四、虚拟屏幕模式」。
- **停止时自动还原分辨率**：仅分辨率模式，建议保持打开，见「五、分辨率模式」。
- **分辨率控制**：仅分辨率模式，「设置分辨率」「还原分辨率」两个按钮，用于手动切换。

**游戏内设置**：

与模拟器版相同——语言设为简体中文，打开**光晕效果**和**颜色分级**（见[模拟器使用指南](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-Emulator.zh-CN)的游戏设置部分）。

## 四、虚拟屏幕模式（推荐优先使用）

真机设置分组里打开「在虚拟屏幕运行游戏」即可：

- 启动实例时在 Android 内创建 `720x1280 @ 240dpi` 虚拟屏幕，游戏在其中运行，NKAS 直接读取画面并发送触控，主屏分辨率不变、可正常继续使用手机。
- 启动时游戏会自动重启进虚拟屏幕；停止实例时虚拟屏幕自动释放，强制停止由 WebUI 兜底清理。

## 五、分辨率模式（备选）

NKAS 的模板和坐标基准是 **720x1280 @ 240dpi**，分辨率模式下的工作流程是：

1. **启动实例时**：自动把手机分辨率改为 `720x1280`DPI `240`。
2. **停止实例时**：自动 `wm size reset` + `wm density reset` 恢复原生分辨率。

> ⚠️ **修改分辨率会杀掉前台应用**。如果游戏已经在前台运行，启动脚本会导致游戏冷启动重进——**正确顺序是先启动 NKAS，让脚本自己拉起游戏**。停止脚本恢复分辨率时，正在运行的游戏同样会重载。

## 六、其他

- **自动解锁运行**：暂不支持。
- 部分刘海屏、挖孔屏可能不支持，因为游戏画面上方会被占用一部分，有些系统可以自行调整相关设置，有些不行

---

# 安卓真机运行 NKAS + 安卓真机运行游戏

前置条件：

1. 从 GitHub 下载安装的 Termux（Play 商店的是阉割版）
2. 可以流畅访问 GitHub 的网络

## 一、更新 Termux 并安装基础工具

```bash
pkg update
pkg upgrade -y
pkg install -y git proot-distro
```

## 二、下载 NKAS 项目

```bash
git clone https://github.com/megumiss/NIKKEAutoScript.git
cd ~/NIKKEAutoScript
```

## 三、创建配置文件

```bash
cp config/deploy.template-docker-cn.yaml config/deploy.yaml
```

## 四、安装 NKAS 镜像

```bash
proot-distro install megumiss/nkas:latest --name nkas
```

## 五、启动 NKAS

```bash
proot-distro run -b "$HOME/NIKKEAutoScript:/app/NIKKEAutoScript" -w /app/NIKKEAutoScript nkas -- /usr/local/bin/python gui.py
```

PaddleOCR 对 ARM64 Linux 环境的稳定性适配有问题，线程越多越容易崩溃。如遇崩溃，请在 **实例 → NKAS（⚙️）→ 优化设置 → OCR 线程数** 中将线程数改为 `1`。

## 六、查看 NKAS WebUI

浏览器访问：http://127.0.0.1:12271

如果无法正常访问，可能是 Termux 被限制后台了，去设置一下不限制后台运行。
