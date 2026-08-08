# NIKKEAutoScript (NKAS) 更新指南

> **寻求帮助**  
> 如果在更新过程中遇到问题，你可以通过以下方式获取帮助：
> - 在 [GitHub Issues](https://github.com/megumiss/NIKKEAutoScript/issues) 提交问题
> - 加入划水 QQ 群：[823265807](https://qm.qq.com/q/ibQKuQI9Ko)

---

## 日常需要做什么

**通常什么都不用做。** 保持默认配置时，NKAS 会在启动时和运行中自动完成源码更新：

- 每次启动时自动拉取最新源码并安装依赖（见「启动时更新」）
- 运行中后台定时检查新版本，并在每天凌晨的指定时间自动重启完成更新（见「运行中自动更新」）

只有以下情况才需要手动干预：想立刻更新到最新版本、更新失败需要排查、或你主动关闭了自动更新。

---

## 两条更新通道

NKAS 有**两条相互独立的更新通道**，请注意区分：

| 通道 | 更新对象 | 更新方式 |
|------|----------|----------|
| **源码更新** | 脚本本体（Python 代码、模板图、界面文案等） | git 拉取最新提交 + pip 安装依赖 |
| **启动器更新（桌面端更新）** | `nkas.exe` 桌面壳程序本身 | 下载校验后替换 `nkas.exe` 并自动重启 |

两条通道的版本互不影响：**桌面端的版本号独立于项目的 Release 版本号**，脚本源码有更新不代表启动器有更新，反之亦然。

---

## 自动更新如何工作

### 启动时更新

每次启动 NKAS 时，启动器会先执行一次源码更新：

1. `AutoUpdate: true` 时，自动执行 git 拉取，将源码更新到所选分支的最新提交
2. `InstallDependencies: true` 时，自动安装/补齐 Python 依赖

> 💡 **更新失败不会阻断启动**  
> 启动时更新失败（例如网络不通）时，NKAS 会跳过更新继续启动，并在 Web UI 中弹出「自动更新失败」的通知；更新成功时也会弹出提示，显示更新到的版本与包含的提交数。

### 运行中自动更新

NKAS 运行期间，内置更新器在后台工作：

1. 每隔「检查更新间隔」（`CheckUpdateInterval`，默认 5 分钟）执行一次 `git fetch` 并比对提交；发现新版本时，Web UI 会提示「发现新版本，可在更新页更新」
2. 每天到达「每日自动重启时间」（`AutoRestartTime`，默认 03:50）时，如果检测到有更新，NKAS 会等待正在运行的实例结束后自动执行更新并重启，**重启后会自动恢复重启前正在运行的实例**；等待超过 10 分钟实例仍未结束时，将强制停止后更新

> ⚠️ **注意**  
> 定时重启更新依赖 `EnableReload: true`（默认值）。如果将 `EnableReload` 改为 `false`，定时检查仍会发现新版本，但不会在 `AutoRestartTime` 自动重启更新，需要在「更新」页手动更新。

---

## 手动更新

### Web UI 更新页

点击 Web UI 左侧边栏的「⚙️ 更新」进入更新页面，页面分为「源码更新」「启动器更新」两个区块和「更新记录」列表。

「源码更新」区块显示当前版本（提交号），提供以下操作：

- **检查更新**：立即检查一次是否有新版本
- **立即更新**：检测到新版本后出现。点击后会等待运行中的实例结束再执行更新，更新完成后自动重启并刷新页面；更新过程中可以随时取消，取消后会恢复被暂停的实例
- **重试更新**：上次更新失败后出现，点击重新执行更新
- **强制重启**：不更新，直接重启 NKAS 后端（会中断正在运行的任务，需确认）

「更新记录」列表显示最近的提交记录，并标注当前所在的版本。

### updater.bat

双击运行项目根目录下的 `updater.bat`（内容为 `start .\toolkit\python.exe .\deploy\installer.py`），它会重新拉取项目并安装环境，是安装失败/环境损坏时的官方修复入口。

---

## 桌面端（启动器）更新

桌面端更新**仅针对 `nkas.exe` 桌面壳本身**（1.x 版本的 Tauri 桌面端），与源码更新完全独立：

- 使用浏览器访问 Web UI 时，「启动器更新」区块不可用（按钮禁用，并提示「此功能仅在1.x版本中可用」）
- 桌面端**启动时会在后台自动检查一次**更新；发现新版本时会弹出提示，可在「更新」页的「启动器更新」区块手动检查或点击「立即更新」
- 更新会**中断正在运行的任务并自动重启程序**，点击更新前需要确认
- 更新包下载后会校验文件大小与 SHA-256，替换失败会自动回滚到旧版本；更新过程日志记录在 `log/` 目录下日期开头的 `*_desktop.txt` 文件中

更新来源由「桌面端更新清单地址」（`DesktopUpdateManifest`）配置项控制：

| 取值 | 说明 |
|------|------|
| `https://nkas.megumiss.top/releases/latest/nkas-desktop.json`（默认） | 官方服务器，国内用户速度更快 |
| `https://github.com/megumiss/NIKKEAutoScript/releases/latest/download/nkas-desktop.json` | 从 GitHub Release 更新 |
| 留空 | 禁用桌面端更新检查 |

> 💡 **提示**  
> 桌面端的版本号独立于项目的 Release 版本号，不要因为项目发布了新 Release 就认为启动器一定有更新，以「启动器更新」区块显示的检查结果为准。

---

## 更新相关配置项（参考）

所有更新相关配置都位于 `config/deploy.yaml` 文件中，可以直接编辑该文件，也可以在 Web UI 的「**部署**」页在线修改。一般情况下无需改动，以下内容供需要自定义时参考。

> ⚠️ **注意**  
> 修改部署配置可能导致更新失败或程序无法启动，**修改需要重启后生效**，请谨慎操作。部署页提供「还原默认」功能，可按模板（国际 / 大陆 / Docker国际 / Docker国内）一键还原。

### Git 段（更新来源）

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `Repository` | 见表下说明 | NKAS 仓库地址 |
| `Branch` | `master` | 更新分支 |
| `GitExecutable` | `./toolkit/Git/mingw64/bin/git.exe` | git 可执行文件路径，一键安装包用户使用默认的内置 git 即可 |
| `GitProxy` | `null` | git 代理 |
| `SSLVerify` | `true` | SSL 证书校验 |
| `AutoUpdate` | `true` | 启动时自动更新 NKAS（见「启动时更新」） |

- `Repository` 可选值：国内用户首选 `https://git.megumiss.top/megumiss/NIKKEAutoScript`（国内模板默认值），下载更快更稳定；Gitee 源 `https://gitee.com/megumiss/NIKKEAutoScript` 为备选（可能需要登录）；国际用户使用 GitHub 源 `https://github.com/megumiss/NIKKEAutoScript`（国际模板默认值）
- `Branch`：普通用户使用 `master` 稳定分支；开发者可切换 `dev` 等分支体验新功能
- `GitProxy`：国内用户可填写本地 http 代理（`http://127.0.0.1:{port}`）或 socks5 代理（`socks5://127.0.0.1:{port}`）
- `SSLVerify`：处于不受信的网络环境时可改为 `false`

### Python 段（依赖安装）

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `PypiMirror` | 见表下说明 | PyPI 镜像源，影响依赖包的下载速度 |
| `InstallDependencies` | `true` | 启动时自动安装/补齐 Python 依赖 |
| `RequirementsFile` | `requirements.txt` | 依赖清单文件路径，**Docker 部署使用 `./deploy/docker/requirements.txt`** |

- `PypiMirror` 默认值：国内模板为阿里源 `https://mirrors.aliyun.com/pypi/simple`，国际模板为 `null`（使用 PyPI 官方源）

### Update 段（自动更新行为）

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `EnableReload` | `true` | 启用自动更新与内置更新器（热重载）功能 |
| `CheckUpdateInterval` | `5` | 检查更新间隔（分钟），填 `0` 表示禁用定时检查 |
| `AutoRestartTime` | `03:50` | 每日自动重启时间，填 `null` 表示禁用 |
| `DesktopUpdateManifest` | `https://nkas.megumiss.top/releases/latest/nkas-desktop.json` | 桌面端更新清单地址（见「桌面端（启动器）更新」） |

- `EnableReload` 改为 `false` 后，自动重启更新将不会执行
- `AutoRestartTime`：如果此时检测到有更新，NKAS 会自动重启完成更新，并恢复重启前正在运行的实例

---

## 更新失败排查

更新失败绝大多数是网络问题，按以下顺序排查：

1. **更换更新源**：将 `Repository` 改为 `https://git.megumiss.top/megumiss/NIKKEAutoScript`（国内首选）或 `https://github.com/megumiss/NIKKEAutoScript`（国际），也可在「部署」页修改
2. **配置代理**：在 `GitProxy` 中填写本地代理地址（`http://127.0.0.1:{port}` 或 `socks5://127.0.0.1:{port}`）
3. **检查依赖安装**：依赖包下载失败时，将 `PypiMirror` 改为国内镜像（如阿里源 `https://mirrors.aliyun.com/pypi/simple`）
4. **使用 updater.bat 修复**：双击运行项目根目录下的 `updater.bat`（见「手动更新」）

> 💡 更多更新相关报错（如 `reject by gitee`、弹出 Git 凭据管理器等）的解决方案，请参阅 [常见问题](https://github.com/megumiss/NIKKEAutoScript/wiki/Frequently-Asked-Questions.zh-CN)。

---

## Docker 部署的更新

Docker 部署（`deploy/docker/`）下，NKAS 的更新分为两个层面：

### 容器内源码更新（与 Windows 一致）

`docker-compose.yml` 会将项目目录挂载进容器（`.:/app/NIKKEAutoScript:rw`），容器内同样运行内置更新器。因此：

- 保持 `AutoUpdate` / `CheckUpdateInterval` / `AutoRestartTime` 等配置即可让容器内的 NKAS 自动更新源码，更新直接作用于宿主机上的项目目录
- 也可以在 Web UI「更新」页手动更新，方式与 Windows 完全相同
- Docker 部署请使用 Docker 专用模板（`config/deploy.template-docker.yaml` / `deploy.template-docker-cn.yaml`，可在「部署」页一键还原），与 Windows 模板的主要差异：
  - `GitExecutable`: `/usr/bin/git`
  - `PythonExecutable`: `/usr/local/bin/python`
  - `RequirementsFile`: `./deploy/docker/requirements.txt`

### 镜像（基础环境）更新

容器镜像提供的是 Python 与系统依赖等基础环境，镜像内并不包含 NKAS 源码（源码来自挂载目录）。当需要更新基础环境时，重新构建或拉取镜像（`docker-compose.yml` 中镜像为 `megumiss/nkas:latest`，构建上下文为 `deploy/docker/`）并重建容器即可。
