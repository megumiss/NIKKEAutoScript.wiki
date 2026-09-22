## 后台运行

NKAS同时支持PC端和模拟器（安卓），虽然模拟器天然支持后台运行，但是SU禁止模拟器登录，所以只能用 **其他的安卓设备** 来绕过模拟器检测实现后台使用。

PC端方面，NKAS 现已支持后台运行：详见 [控制方案](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client.zh-CN#控制方案)。
但脚本的鼠标键盘输入仍然依赖真实的交互式桌面会话，锁屏、无登录会话等场景下无法工作；如需锁屏挂机或完全独立的挂机会话，请使用 **远程本地多用户桌面** 方案（详见下文 PC端方案）。

按客户端类型选择方案：

**PC端**
- 游戏窗口想被遮挡、不抢前台 → 将 `鼠标控制方案` 设置为 `postmessage`（后台模式），详见 [控制方案](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client.zh-CN#控制方案)
- 需要锁屏挂机 / 完全独立的挂机会话 → [PC端方案（远程多用户桌面）](#pc端方案)

**Mac端**
- 使用 M 芯片 Mac → [M芯片的Mac](#m芯片的mac)

**安卓端**（天然支持后台，但需非模拟器安卓环境绕过 SU 检测）
- 有闲置的 ARM 开发板 → [3588/3568开发板（redroid）](#35883568开发板redroid)
- 没有本地安卓设备，愿意付费 → [云手机（网络adb）](#云手机网络adb)

此外，NKAS 本身支持 [Docker 部署](#docker部署)，适合在服务器/NAS 上 24 小时运行（配合安卓设备方案使用）。

### PC端方案

**适用人群**：只有一台 Windows PC，想在正常使用电脑的同时让脚本在后台挂机。

核心思路：鼠标输入必须发生在一个真实登录的桌面会话中，因此通过远程多用户桌面为脚本开一个独立的用户会话，让脚本在该会话内前台运行，本机正常使用的会话互不影响。

参考：

- [NKAS PC端后台使用](https://www.bilibili.com/video/BV1wcHszLE6S)
- [三月七的远程多用户指南](https://m7a.top/#/assets/docs/Background)

### M芯片的Mac

**适用人群**：主力设备是 M 芯片 Mac 的用户。

已知信息：安装 MuMu 模拟器的 Mac arm 版可以绕过模拟器检测；NKAS 侧理论上可以用 Docker 部署（见下文 [Docker部署](#docker部署) 一节）。

> **待补充/待验证**：本文作者没有相关设备，该方案尚无完整教程，需要自己研究。

### 安卓端方案

安卓端天然支持后台运行，但 SU 禁止模拟器登录，需要使用非模拟器的安卓环境来绕过检测。以下方案均通过 adb 让 NKAS 连接控制安卓设备，可根据手头条件选择。

#### 3588/3568开发板（redroid）

**适用人群**：有闲置的 ARM 开发板（或愿意购入，价格 500-1000 不等），并具备一定 Linux 和 Docker 知识（安装和异常处理会用到）。

设备要求：推荐 3588、3568 核心的开发板，内存 8G 或以上，且适配的系统可以正常调用 GPU。

在开发板上用 Docker 运行 [redroid](https://github.com/remote-android/redroid-doc) 容器获得完整的安卓系统，在容器内安装并运行游戏；NKAS 通过 adb 连接 redroid 容器进行操作。redroid 支持多开容器，可以同时挂多个游戏（比如同时挂碧蓝航线和明日方舟）。

这一方案已经过验证可以正常使用。NKAS 侧可以跑在另一台 x86 设备上，也可以与游戏同板部署。

> **待补充**：具体搭建步骤（系统刷机、GPU 驱动适配、redroid 容器参数等）与板子和系统镜像强相关，尚未整理成文档。

#### 云手机（网络adb）

**适用人群**：没有本地安卓设备，愿意付费使用云手机服务（比如星界链）的用户。

云手机上无法同时部署 NKAS，因此需要在本机（或另一台设备）运行 NKAS，再通过网络 adb 连接云手机。

配置方式：云手机厂商一般会提供 adb 连接地址（`IP:端口` 形式），在 NKAS 的模拟器 Serial 配置中直接填入该地址即可，NKAS 支持任意 `host:port` 形式的网络 adb serial。

> 注意：脚本速度受限于网络带宽和云手机性能，截图和操作延迟会比本地设备明显更高，建议适当放宽任务等待时间。该方案理论上支持，但尚未实测。

### Docker部署

**适用人群**：想在服务器或 NAS 上 24 小时运行脚本，并有一台可网络 adb 连接的安卓设备。

NKAS已官方支持 Docker 部署，仓库内提供：

- `docker-compose.yml`：使用 `megumiss/nkas:latest` 镜像（或本地构建），host 网络模式，将整个仓库目录挂载进容器
- `deploy/docker/Dockerfile`：镜像构建文件
- `config/deploy.template-docker.yaml` 和 `config/deploy.template-docker-cn.yaml`：Docker 环境的部署配置模板（后者为国内镜像源）

容器内没有桌面环境，因此 Docker 部署适合配合 **安卓设备（网络 adb）** 使用，不适合跑PC端。
