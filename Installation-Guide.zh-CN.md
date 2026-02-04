# NIKKEAutoScript (NKAS) 安装指南

> **寻求帮助**  
> 如果在安装或使用过程中遇到问题，你可以通过以下方式获取帮助：
> - 在 [GitHub Issues](https://github.com/megumiss/NIKKEAutoScript/issues) 提交问题
> - 加入划水 QQ 群：[823265807](https://qm.qq.com/q/ibQKuQI9Ko)

---

## 安装教程概览

- **Windows 用户**：请下载 Releases 中的安装包（仅适用于 Windows 系统）
- **Linux 用户**：通过 Docker 安装，无需下载预编译包

> 💡 **重要提示**：  
> 目前仅支持PC客户端、arm架构的模拟器和安卓设备，x86模拟器会被禁止登录  
> 本项目基于 [Alas](https://github.com/LmeSzinc/AzurLaneAutoScript) （旧版本）开发，~~设备支持信息可参考 [Alas 设备支持文档](https://github.com/LmeSzinc/AzurLaneAutoScript/wiki/Emulator_cn)。~~  
> ~~目前已测试通过的模拟器包括：**MuMu5.0、MuMu12 和 蓝叠5国际版（Android13）**~~。  

---

## Windows 安装指南

### 1. 获取安装包

1. 访问 [GitHub Releases 页面](https://github.com/megumiss/NIKKEAutoScript/releases)
2. 下载 **NKAS_xxx** 字样的 7Z 压缩包；如果你是小白，请直接下载 **NKAS_xxx_full-cn** 字样的 7Z 压缩包（**不要在项目主页右上角下载源代码 Source Code**）
3. 解压安装包到本地目录（建议使用**英文路径**）
   - 完整安装/解压需要约 **2 GB** 的磁盘空间

> ⚠️ **路径注意事项**  
> 请务必使用**纯英文路径**解压安装包，包含中文或特殊字符的路径可能导致安装失败。

### 2. 编辑安装配置

> ⚠️ 如果你下载的是 **NKAS_xxx_full-cn** 字样的 7Z 压缩包可直接跳过此步
1. 打开解压后的文件夹，找到 `config/deploy.yaml` 配置文件
2. 根据你的网络环境进行修改（国际用户可跳过此步骤）

#### 国内用户必改配置

> ⚠️ 如果你下载的是 **NKAS_xxx_full-cn** 字样的 7Z 压缩包可直接跳过此步  

对于中国大陆用户，建议修改以下两项配置：

```yaml
Repository: 'https://gitee.com/megumiss/NIKKEAutoScript'
```

```yaml
PypiMirror: 'https://mirrors.aliyun.com/pypi/simple'
```

> 💡 **配置技巧**  
> 你可以直接将 `deploy.template-cn.yaml` 文件的内容覆盖到 `deploy.yaml` 中，这样可以一次性完成国内源配置。

### 3. 完成安装

> ⚠️ 如果你下载的是 **NKAS_xxx_full-cn** 字样的 7Z 压缩包可直接跳过此步
1. 双击运行根目录下的 `updater.bat`
2. 等待脚本自动完成安装过程（约 2-3 分钟）
   - 脚本将自动拉取项目、安装环境
   - 正常情况下你会看到很多个进度条，进度条结束即安装完成

> ⚠️ **安装过程提示**  
> 安装过程中请**不要关闭命令行窗口**，完成后命令行窗口会自动关闭。

### 4. 启动 NKAS

安装完成后，双击 `nkas.exe` 启动程序（如果你的游戏客户端为windows，则必须以管理员启动 `nkas.exe`），NKAS 桌面端将自动打开。

> 💡 **替代启动方案**  
> 如果杀毒软件误报 `nkas.exe` 为病毒，你可以将 `deploy/launcher/nkas.bat` 复制到项目根目录替代启动，两者功能完全相同。

---

## 安装常见问题解决

### ❌ 杀毒软件误报问题

**问题现象**：杀毒软件提示 `nkas.exe` 是病毒

**解决方案**：
1. 将 `nkas.exe` 或者脚本目录添加到杀毒软件白名单
2. 或使用 `deploy/launcher/nkas.bat` 替代 `nkas.exe` 启动

> 💡 **原因说明**：  
> `nkas.exe` 是由 bat 打包而成的 exe 文件，部分杀毒软件会误判为可疑程序，但实际是安全的。

### ❌ 安装过程出错

**问题现象**：  

  <img src="assets/install/install_error1.png" alt="安装错误示例1" width="600">

  <img src="assets/install/install_error2.png" alt="安装错误示例2" width="600">

**解决方案**：
1. 检查 `config/deploy.yaml` 配置文件是否设置正确
2. 确认是否已按"编辑安装设置"步骤配置国内源
3. 重新运行 `updater.bat`

> 💡 **常见原因**：  
> 国内用户通常是因为**未配置国内源**导致网络连接问题。

### ❌ PyPI 包下载失败

**问题现象**：
```
ERROR: Could not find a version that satisfies the requirement XXX
ERROR: No matching distribution found for XXX
```

**解决方案**：
1. 首先尝试重新运行 `updater.bat`
2. 如问题依旧，修改 `PypiMirror` 为其他国内镜像源：

| 镜像源 | 地址 |
|--------|------|
| **阿里源** | `https://mirrors.aliyun.com/pypi/simple/` |
| **清华源** | `https://pypi.tuna.tsinghua.edu.cn/simple` |
| **豆瓣源** | `https://pypi.douban.com/simple/` |

> ⚠️ **重要提示**：  
> 清华大学 PyPI 镜像可能会因大量下载而阻断请求（显示"尊敬的访问者"提示），此时请**切换至阿里源**。

### ❌ NKAS 启动后白屏

**问题现象**：  

  <img src="assets/install/install_white.png" alt="白屏问题示例" width="600">

**解决方案**：
1. 确认项目是否在 **英文路径** 下
2. 多次尝试使用 `CTRL+R` 刷新页面
3. 打开系统终端或者Powershell, 执行 `netsh winsock reset`，并重启电脑
4. 修改 `config/deploy.yaml` 中的 `EnableReload` 为 `false`
5. 修改 `config/deploy.yaml` 中的 `WebuiHost` 为 `127.0.0.1`，或者修改 `WebuiPort` 为其他端口
6. 确认 `updater.bat` 执行成功没有报错
7. 如果你使用了固定ip或者dns，请尝试更改后重试
8. 更换pip源，重新执行 `updater.bat` 
9. 参考 [Issue #876](https://github.com/LmeSzinc/AzurLaneAutoScript/issues/876#issuecomment-1011963386) 中的解决方案（未测试）
10. 重装电脑

---

## Linux 安装指南 (Ubuntu)

> ⚠️ **前提要求**  
> 本指南假设你已具备基本的 Linux 操作知识，以 Ubuntu 20.04/22.04 为例。

### 1. 准备运行环境

#### 1.1 更新系统
```bash
sudo apt update && sudo apt upgrade -y
```

#### 1.2 安装 Git
```bash
sudo apt install git -y
```
验证安装：`git --version`

#### 1.3 安装 Docker

```bash
# 安装依赖
sudo apt install ca-certificates curl gnupg lsb-release -y

# 添加 Docker 官方 GPG 密钥
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# 设置 Docker 仓库
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 安装 Docker
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io -y

# 验证安装
sudo docker --version
```

> ⚠️ **Docker 安装问题**  
> 如遇网络问题，可尝试配置国内镜像源：
> ```bash
> sudo mkdir -p /etc/docker
> echo '{"registry-mirrors": ["https://registry.docker-cn.com"]}' | sudo tee /etc/docker/daemon.json
> sudo systemctl restart docker
> ```

#### 1.4 配置 Docker 用户权限 (推荐)
```bash
sudo usermod -aG docker $USER
```
> ⚠️ **重要**：执行后需**重新登录**或重启终端，使组权限生效。

#### 1.5 安装 docker-compose
```bash
# 推荐使用现代 Docker Compose 插件
sudo apt install docker-compose-plugin -y

# 验证安装
docker compose version
```

> 💡 **替代方案**：  
> 如上述命令不可用，可通过 pip 安装：
> ```bash
> sudo apt install python3-pip -y
> pip3 install docker-compose
> docker-compose --version
> ```

#### 1.6 验证 Docker 环境
```bash
docker run hello-world
```
> ✅ **成功标志**：看到 "Hello from Docker!" 欢迎信息

---

### 2. 获取 NKAS 代码

```bash
# 从 GitHub 克隆 (国际用户)
git clone https://github.com/megumiss/NIKKEAutoScript

# 或从 Gitee 克隆 (国内用户)
git clone https://gitee.com/megumiss/NIKKEAutoScript
```

> 💡 **网络问题解决**：  
> 如遇网络问题，可尝试多次重试，或使用国内镜像仓库。

```bash
cd NIKKEAutoScript
```

### 3. 运行 NKAS

```bash
# 复制配置文件
mv -f config/deploy.template-docker-cn.yaml config/deploy.yaml
# 下载 Docker 镜像
docker pull megumiss/nkas:latest
# 启动容器
docker compose up -d
```

> ✅ **成功标志**：  
> - 容器启动成功后，可通过浏览器访问 `http://127.0.0.1:12271`
> - 默认端口为 `12271`，如需修改请编辑 `config/deploy.yaml` 文件

---

## 从旧版 NKAS 迁移

如需从旧版 NKAS 迁移到新版，请执行以下操作：

1. 从旧版客户端复制以下文件：
   - `config/deploy.yaml`（安装配置）
   - `config/nkas.json`（用户设置）
   - `config/nkas.acc`（账号信息）
2. 将这些文件粘贴到新版安装目录的 `config` 文件夹中
3. 正常安装新版客户端

> 💡 **迁移提示**：  
> 大多数设置会自动保留，但某些新功能可能需要重新配置。