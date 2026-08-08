# NIKKEAutoScript (NKAS) 安装指南

本页带你从零完成 NKAS 的安装与首次启动。Windows 用户按顺序往下看即可；Linux 用户请直接跳到「Linux / Docker」一节。

> **遇到问题？** 在 [GitHub Issues](https://github.com/megumiss/NIKKEAutoScript/issues) 提交问题，或加入划水 QQ 群：[823265807](https://qm.qq.com/q/ibQKuQI9Ko)。

> 💡 **设备支持**：仅支持 PC 客户端、arm 架构模拟器和安卓设备，x86 模拟器会被禁止登录。本项目基于 [Alas](https://github.com/LmeSzinc/AzurLaneAutoScript)（旧版本）开发。

---

## 1. 下载安装包（Windows）

前往 [GitHub Releases](https://github.com/megumiss/NIKKEAutoScript/releases) 下载 7Z 压缩包（**不要**下载主页右上角的 Source Code）：

| 安装包 | 适合人群 | 说明 |
|--------|----------|------|
| `NKAS_xxx_full-cn.7z` | 国内新手（推荐） | 已预装环境和国内源，解压即用 |
| `NKAS_xxx.7z` | 其他用户 | 需运行 `updater.bat` 在线安装环境，国内用户需先配置国内源 |

解压到**纯英文路径**（中文或特殊字符路径可能导致安装失败），完整解压约需 **2 GB** 磁盘空间。

## 2. 安装与首次启动

> ⚠️ 使用 `NKAS_xxx_full-cn.7z` 的用户：跳过第 1、2 步，直接启动。

1. **编辑配置**（仅非 full-cn 包）：打开 `config/deploy.yaml`，国内用户按下文「基本配置」确认国内源，国际用户可跳过。
2. **运行安装**（仅非 full-cn 包）：双击根目录 `updater.bat`，等待自动拉取项目并安装环境（约 2-3 分钟，多个进度条走完即完成）。**过程中不要关闭命令行窗口**，完成后窗口会自动关闭。
3. **启动**：双击 `nkas.exe` 打开桌面端；如果游戏是 PC 客户端，必须**以管理员身份运行** `nkas.exe`。
4. **等待首次更新**：首次启动会自动更新桌面端和项目代码，可能需要几分钟、界面停留在加载状态，**属于正常现象，请勿反复关闭重开**。更新失败时检查网络后重试，或重新运行 `updater.bat`。

> 💡 **首次启动会自动做什么**
> - **桌面端自更新**：按 `deploy.yaml` 中的 `DesktopUpdateManifest` 更新桌面端本身，默认使用国内源（模板注释中有 GitHub 源地址可切换）。
> - **项目自动更新**：`AutoUpdate: true`（默认）时自动拉取项目代码并安装依赖。
>
> 部分杀毒软件可能误报 `nkas.exe`，处理方法见下文「常见问题」。

## 3. 基本配置

`config/deploy.yaml` 中与安装相关的关键项：

| 配置项 | 说明 | 国内用户建议 |
|--------|------|--------------|
| `Repository` | 项目代码源 | `https://git.megumiss.top/megumiss/NIKKEAutoScript` |
| `PypiMirror` | Python 包镜像 | `https://mirrors.aliyun.com/pypi/simple`（更多镜像见常见问题 Q3） |
| `AutoUpdate` | 启动时自动更新项目 | 默认 `true` |
| `DesktopUpdateManifest` | 桌面端更新源 | 默认国内源，网络好可切换 GitHub 源 |
| `EnableStatistics` | 匿名使用统计 | 默认 `true`，改为 `false` 可关闭 |

> 💡 国内用户也可以直接用 `config/deploy.template-cn.yaml` 的内容整体覆盖 `deploy.yaml`，一次性完成国内源配置。Gitee 仓库（`https://gitee.com/megumiss/NIKKEAutoScript`）可作备选，但访问**可能需要登录**，不推荐。

**关于匿名统计**：每天启动时最多上报一次，仅包含随机匿名 ID、源码 commit hash、操作系统平台、屏幕分辨率，不含账号、配置等任何个人数据。

## 4. 从旧版本迁移

将旧版目录中的以下文件复制到新版 `config/` 文件夹，再正常安装新版即可：

- `config/deploy.yaml`（安装配置）
- `config/nkas.json`（用户设置）
- `config/nkas.acc`（账号信息）

大多数设置会自动保留，个别新功能可能需要重新配置。

## 5. Linux / Docker

Linux 无需预编译包，通过 Docker 运行。以下以 Ubuntu 20.04/22.04 为例，假设你已具备基本的 Linux 操作知识。

### 5.1 安装 Docker 环境

```bash
# 更新系统并安装基础依赖
sudo apt update && sudo apt upgrade -y
sudo apt install git ca-certificates curl gnupg lsb-release -y

# 添加 Docker 官方 GPG 密钥与仓库
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 安装 Docker 与 Compose 插件
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin -y

# （推荐）将当前用户加入 docker 组，执行后需重新登录或重启终端
sudo usermod -aG docker $USER

# 验证：看到 "Hello from Docker!" 即成功
docker run hello-world
```

> 💡 **网络问题**
> - 拉取镜像失败：在 `/etc/docker/daemon.json` 中写入 `{"registry-mirrors": ["https://registry.docker-cn.com"]}`，然后 `sudo systemctl restart docker`。
> - `docker-compose-plugin` 不可用：改用 pip 安装，`sudo apt install python3-pip -y && pip3 install docker-compose`。

### 5.2 获取代码并启动

```bash
# 克隆代码（二选一，国内用户推荐第二条）
git clone https://github.com/megumiss/NIKKEAutoScript
git clone https://git.megumiss.top/megumiss/NIKKEAutoScript
cd NIKKEAutoScript

# 选择配置模板：国内用户用 -cn 模板，国际用户改用 deploy.template-docker.yaml
mv -f config/deploy.template-docker-cn.yaml config/deploy.yaml

# 拉取镜像并启动
docker pull megumiss/nkas:latest
docker compose up -d
```

> ✅ 容器启动成功后，浏览器访问 `http://127.0.0.1:12271`（默认端口，可在 `deploy.yaml` 中修改）。
> 两个模板的区别：`-cn` 模板预配置了国内 Git 源和 PyPI 镜像；不带 `-cn` 的使用 GitHub 和官方 PyPI 源。

## 常见问题

**Q1：杀毒软件报毒 `nkas.exe`？**
属误报，放心加白名单即可。`nkas.exe` 是 Rust 编译的 Tauri 2 桌面端程序，未做商业代码签名，容易被误判。将 `nkas.exe` 或程序目录加入杀毒软件白名单；仍被拦截可暂时关闭实时监控后重试。

**Q2：`updater.bat` 安装报错？**
国内用户最常见的原因是**未配置国内源**。按下文截图对照后，检查 `config/deploy.yaml` 的国内源配置（见「基本配置」），再重新运行 `updater.bat`。

<img src="assets/install/install_error1.png" alt="安装错误示例1" width="600">

<img src="assets/install/install_error2.png" alt="安装错误示例2" width="600">

**Q3：PyPI 包下载失败（`No matching distribution found for XXX`）？**
先重新运行 `updater.bat`；仍失败则在 `deploy.yaml` 中把 `PypiMirror` 换成其他国内镜像：

| 镜像源 | 地址 |
|--------|------|
| 阿里源 | `https://mirrors.aliyun.com/pypi/simple/` |
| 清华源 | `https://pypi.tuna.tsinghua.edu.cn/simple` |
| 豆瓣源 | `https://pypi.douban.com/simple/` |

> ⚠️ 清华源可能因大量下载阻断请求（显示"尊敬的访问者"），此时请切换至阿里源。

**Q4：启动后白屏？**
最常见的原因是缺少 **WebView2 Runtime**（NKAS 界面依赖它渲染），请按优先级依次排查：

<img src="assets/install/install_white.png" alt="白屏问题示例" width="600">

1. 前往 [微软官网](https://developer.microsoft.com/microsoft-edge/webview2/) 下载安装或修复 WebView2 Runtime（Windows 11 一般已预装）。
2. 确认项目在**纯英文路径**下。
3. 多次 `Ctrl+R` 刷新界面。
4. 修改 `deploy.yaml` 中的 `HardwareAcceleration`（切换硬件加速开关）后重启桌面端。
5. 界面显示比例异常或模糊时，修改 `DpiScaling` 后重启桌面端。
6. 打开系统终端或 PowerShell 执行 `netsh winsock reset`，并重启电脑。
7. 将 `WebuiHost` 改为 `127.0.0.1`，或将 `WebuiPort` 改为其他端口。
8. 确认 `updater.bat` 执行成功无报错；必要时更换 pip 源后重新执行。
9. 使用了固定 IP 或 DNS 的，尝试更改后重试。
10. 以上均无效时：将 `EnableReload` 设为 `false`（旧版本遗留机制，与白屏无直接关联，仅作最后尝试）、参考 [Issue #876](https://github.com/LmeSzinc/AzurLaneAutoScript/issues/876#issuecomment-1011963386)（未测试）、或重装系统。
