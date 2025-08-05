# 施工中。。。

> **寻求帮助**
>
> 如果你在安装过程中有疑问，可以提交 Issue，或者加入 NKAS 的 QQ 群询问，群号`823265807`。

# 安装教程

Releases中的安装包仅适用于 Windows 系统，Linux(Docker) 系统下的安装需要按照手动安装教程进行。

补充:也可参阅Alas的[设备支持文档【Emulator_cn】](https://github.com/LmeSzinc/AzurLaneAutoScript/wiki/Emulator_cn)，目前仅测试了mumu12和蓝叠5国际版（Android13），若无相关说明在遵循手动安装教程

### 获取安装包

在 [Github Releases](https://github.com/megumiss/NIKKEAutoScript/releases) 下载带有 NKAS 字样的压缩包，注意不要下载 Source Code。

下载完成后解压安装包。完整安装将需要约 1.5 GB 的空间。

### 完成安装

~~找到安装配置文件 `config/deploy.yaml` ，并根据自己的情况修改。~~

~~对于国内用户，主要需要修改两处，其他保持默认即可。~~

执行根目录下的`update.bat`（需要保证网络良好），脚本将完成从拉取项目，安装环境到准备 ADB 的步骤。通常需要花费 2 - 3 分钟，期间请耐心等待。

### 使用启动器

双击打开 `nkas.exe`，安装完成后，NKAS 桌面端将自动打开。

### 自动安装器常见问题

> #### 我的杀毒软件称 nkas.exe 是病毒
>
> 添加至白名单即可。nkas.exe 是一个由 bat 打包而成的 exe，可能会有杀毒软件误报。如果你不放心，可以使用 `deploy/install/nkas.bat` 替换 `nkas.exe`，它们的功能是一样的。

>#### 我在安装过程中遇到了问题
>
><img src="Installation_cn.assets/install_error.png" alt="install_error" height="360" />
>
>正如安装器所提示的，你需要检查安装配置文件 `config/deploy.yaml` 是否设置正确，然后重新打开 Alas.exe。对于国内用户而言，通常是由于没有按照 “编辑安装设置” 一节，修改为国内源，而导致的。

> #### ERROR: Could not finda version that satisfies the requirement XXX
>
> #### ERROR: No matching distribution found for XXX
>
> 这是因为国内的 pypi 镜像不稳定，你可以尝试重新打开 `Alas.exe`。如果问题未能解决，可以尝试其他国内镜像。
>
> - 清华源：`https://pypi.tuna.tsinghua.edu.cn/simple` --此为 cn 包默认使用的镜像源
> - 豆瓣源：`https://pypi.douban.com/simple/`
> - 阿里源：`https://mirrors.aliyun.com/pypi/simple/`
> - 通过搜索引擎获得更多的国内 pypi 镜像

> #### 我的 Alas 启动后是白屏
>
> <img src="Installation_cn.assets/install_white.png" alt="install_white" height="360" />
>
> 你可以尝试使用 `CTRL+R` 刷新页面，以及尝试 [Issue #876](https://github.com/LmeSzinc/AzurLaneAutoScript/issues/876#issuecomment-1011963386) 中的解决方案。
>


## 开始使用 NKAS

### 设置模拟器

安装mumu12或者蓝叠5国际版，打开模拟器。

1. 安装 uiautomator2，在模拟器中安装`bin\deploy\app-uiautomator.apk`。

   安装完成后，你会在模拟器中看到一个小黄车图标的应用，名为 `ATX`。

2. 进入你的模拟器的设置，将分辨率设置为自定义 `720x1280` 和`240DPI`。

   <img src="Installation_cn.assets/emulator_1.png" alt="emulator_1" height="360" />

3. 如果你使用的是蓝叠模拟器或雷电模拟器，你还需要在模拟器设置中打开 ADB。

   <img src="Installation_cn.assets/emulator_2.png" alt="emulator_2" height="360" />

4. 如果你使用的是 MuMu12，你需要在设置中关闭保活功能。
   
   <img src="Installation_cn.assets/emulator_mumu12.png" alt="emulator_3" height="360" />

5. 在模拟器中安装国际版或者港澳台NIKKE，并登录账号；游戏设置建议参考下图：
   
   <img src="Installation_cn.assets/emulator_mumu12.png" alt="emulator_3" height="360" />
   <img src="Installation_cn.assets/emulator_mumu12.png" alt="emulator_3" height="360" />
   <img src="Installation_cn.assets/emulator_mumu12.png" alt="emulator_3" height="360" />

### 进入 NKAS

双击打开 `nkas.exe`，即开始运行 NKAS。

NKAS 启动时，将自动检查更新，你不需要进行其他操作。绝大多数时候，版本更新都可以通过这个方式自动完成，但遇到与桌面端相关的大版本更新的时，你需要重新下载并安装客户端。

### 修改 NKAS 设置

1. 在侧边栏中，点击设置图标。
2. 根据帮助文本，修改 `模拟器 Serial`，`游戏内服务器`，`优化设置`和。

- 对于 MuMu12 用户，你需要正确填写运行游戏的实例的 `Serial`，当启动模拟器后，这可以在 MuMu12 多开管理器右上角找到。

![setting_1](Installation_cn.assets/setting_1_cn.png)
![setting_2](Installation_cn.assets/setting_2_cn.png)
![setting_2](Installation_cn.assets/emulator_mumu12_2.png)

### 启用任务

1. 在侧边栏中，选择你想运行的任务。你可以同时启用多个任务，Alas 将自动调度它们。
2. 启用这个任务。
3. 修改下方的任务设置 。

![usage_3](Installation_cn.assets/usage_3.png)

### 开始运行

1. 在侧边栏中，点击最上面的图标。
2. 任务队列中会显示所有你开启的任务。
3. 点击 `开始`，NKAS 的任务调度器就会开始运行。

![usage_4](Installation_cn.assets/usage_4.png)



## 从旧的 Alas App 客户端迁移

在安装之前，从旧的客户端找到安装配置 `config/deploy.yaml`，和用户设置 `config/alas.json`。如果你使用了多开，需要找到他们的设置 `config/*.json`，例如 `config/alas2.json`。

将它们复制到新安装包的 `config` 目录下，像往常一样安装。



## 从手动安装的 Alas 迁移

如果你正在或者有意开发 Alas，已经 Clone 了 Alas 的仓库，创建了虚拟环境，安装了相关依赖，配置了 ADB，那么就不需要再安装一份了。

1. 将安装包中的安装配置 `config/deploy.yaml` 复制到 Clone 下来的 Alas 的 `config` 文件夹中，并修改其中的 `GitExecutable`，`PythonExecutable`， `AdbExecutable`。
2. 找到 `toolkit/WebApp/alas.exe`，创建快捷方式，右键-属性-快捷方式，把 `起始位置` 修改为你 Clone 下来的 Alas 的目录
3. 双击打开快捷方式

注意：使用快捷方式会绕开 Alas 启动器，导致你需要手动更新 Alas。因此，这种方法仅推荐给开发人员使用。



## 从网页远程控制 Alas

<img src="Installation_cn.assets/alas_remote.png" alt="alas_remote" height="640" />

Alas 客户端的本质，或者说 Electron 的本质，是 Node.js 服务器 + Chromium 浏览器。因此，你只需要以一下方式中的一种，启动 Alas 的 web server：

- 运行 Alas 客户端
- 在 `console.bat` 中执行 `python gui.py`

然后你就可以在 `http://127.0.0.1:{port}` 访问 Alas，port 默认是 22267。

如果你有幸拥有固定的公网 IP，可以直接通过 `http://{ip}:{port}` 在其他设备上访问 Alas。如果你没有固定的公网 IP（大部分国内用户都是如此），可以使用内网穿透服务，比如 [frp](https://github.com/fatedier/frp) ，以在外部访问 Alas。

注意：将 Alas 暴露到公网上是危险的，任何人都可以停止你的 Alas 或修改你的设置，更糟的是，Alas 自身是不能抵御注入和攻击的。



## 手动安装教程

手动安装教程是为开发者编写的，使用手动安装教程需要有基本的编程知识。如果你不是正在或者有意开发 Alas，那么建议使用自动安装器，不需要阅读这一章节。Mac 和 Linux 系统下也需要手动安装。

### 一、获取 Alas

1. 请使用 Git，不要直接下载源码的 zip 压缩包。

   假设你希望安装在 `D:/AzurLaneAutoScript`，那么就在 `D:/` 执行：


```
git clone https://github.com/LmeSzinc/AzurLaneAutoScript
```

> 如果你遇到了网络连接问题，重试即可

2. 进入目录

```
cd AzurLaneAutoScript
```

### 二、准备运行环境
#### （一）Linux版
由于 Alas 使用 python 版本和依赖都比较旧，这里建议创建一个新的 python 虚拟环境，而不是使用你本机安装的 python。下面以 Anaconda 为例创建虚拟环境，当然，你也可以使用 venv 等。

1. 创建名为 alas 的虚拟环境，你也可以将它命名为任意名字。python 版本必须为 3.7.6。（不要使用 3.8 或更高版本，以免带来麻烦）

```
conda create -n alas python==3.7.6 -y
```

2. 激活刚才创建的虚拟环境：

```
conda activate alas
```

3. 安装依赖（这里使用了豆瓣源）：

```
pip install -r D:\AzurLaneAutoScript\requirements.txt -i https://pypi.douban.com/simple/
```

>如果你遇到了网络连接问题，重试即可

> 如果你遇到了 pip 需要更新的问题
>
> ```
> WARNING: You are using pip version 21.0.1; however, version 21.1.3 is available.
> ```
>
> 可以执行以下命令解决，也可以无视
>
> ```
> python -m pip install --upgrade pip
> ```

> 如果你在安装 Python-Levenshtein 的时候遇到 Microsoft Visual C++ 14.0 is required，可以在 [这里](https://www.lfd.uci.edu/~gohlke/pythonlibs/) 下载它的 wheel 文件，然后用 pip 安装
>
> ```
> pip install python_Levenshtein-0.12.0-cp37-cp37m-win_amd64.whl
> ```


### 四、运行 Alas

1. 在激活虚拟环境后，执行：

```
python gui.py
```

	然后你就可以在 `http://127.0.0.1:{port}` 访问 Alas，port 默认是 22267。

2. 参照 “开始使用 Alas” 一节，进行设置。
