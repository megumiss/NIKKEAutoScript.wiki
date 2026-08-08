## 使用 NKAS - 模拟器

> ⚠️ **封号警告：使用 x86 模拟器大概率会被检测并禁止登录，建议使用 PC 端；arm 版模拟器/redroid 暂时不受影响。**

本指南按线性流程组织：**准备模拟器 → 准备游戏 → 配置 NKAS → 启动运行**。新用户从头按步骤执行即可。

## 一、准备模拟器

### 1. 安装模拟器

推荐使用 **MuMu5.0** / **MuMu12** 或 **蓝叠5国际版**（Android 13）。其他支持的模拟器：

| 模拟器 | 支持情况 |
| --- | --- |
| MuMu 模拟器 / MuMu X / MuMu 12 | ✅ |
| 蓝叠 4 / 5（含 Hyper-V 版本） | ✅ |
| 雷电 3 / 4 / 9 | ✅ |
| 夜神（32 位 / 64 位） | ✅ |
| 逍遥（MEmu） | ✅ |

### 2. 设置分辨率

- 分辨率：`720x1280`
- DPI：`240`

> ⚠️ 脚本会强制校验分辨率，不一致将无法运行。

<img src="assets/usage/emulator_1.png" alt="分辨率设置" width="600">

### 3. 模拟器特定配置

| 模拟器 | 需要的配置 |
| --- | --- |
| 蓝叠 / 雷电 | 在设置中开启 ADB |
| MuMu5.0 / MuMu12 | 关闭"后台挂机时保活运行"功能 |

<img src="assets/usage/emulator_2.png" alt="蓝叠/雷电 ADB 设置" width="600">

<img src="assets/usage/emulator_mumu_1.png" alt="MuMu 设置" width="600">

## 二、准备游戏

1. 安装正确的 NIKKE 客户端：国际服与港澳台服是不同的包（详见下文"游戏客户端"设置）。
2. 将游戏客户端语言设置为 **简体中文**（英文支持尚在进行中，部分功能可能不完全）。
3. 按下图调整游戏内设置：

<img src="assets/usage/game_setting1.png" alt="游戏设置1" width="300">
<img src="assets/usage/game_setting2.png" alt="游戏设置2" width="300">
<img src="assets/usage/game_setting3.png" alt="游戏设置3" width="300">
<img src="assets/usage/game_setting4.png" alt="游戏设置4" width="300">

> ⚠️ **重要**：**光晕效果**和**颜色分级**必须打开。如果游戏设置中没有这两项，请尝试重装游戏或新建模拟器。

## 三、配置 NKAS

### 1. 打开模拟器设置页

主侧边栏进入 **实例** → 选择你的实例 → 展开实例左侧任务栏中的 **NKAS**（⚙️ 图标）分组 → 点击 **模拟器**。

### 2. 关键设置（按顺序配置）

**① 客户端平台**：切换为 **ADB (模拟器)**。

> ⚠️ 该项默认为 Windows (PC端)，模拟器用户必须修改，否则脚本会按 PC 客户端逻辑运行，必然出错。

**② 模拟器 Serial**：建议先保持默认值 `auto`，NKAS 会自动检测正在运行的模拟器。自动检测失败时（例如同时运行了多个模拟器，或所用模拟器不支持自动检测）再手动填写：

| 模拟器 | Serial |
| --- | --- |
| MuMu5.0 / MuMu12 | `127.0.0.1:16384` |
| 雷电 | `emulator-5554` 或 `127.0.0.1:5555` |
| 蓝叠 | `127.0.0.1:5555` |

> 💡 **MuMu 用户**：Serial 可在 MuMu 多开管理器右上角的设置中心（MuMu5.0）或 ADB（MuMu12）中找到：
>
> <img src="assets/usage/emulator_mumu_2.png" alt="MuMu5.0 Serial" width="600">
> <img src="assets/usage/emulator_mumu_3.png" alt="MuMu12 Serial" width="600">

**③ 游戏客户端**：选择模拟器上安装的客户端——`国际`（com.proximabeta.nikke）或 `港澳台`（com.gamamobi.nikke）。

> 💡 只装了一个客户端时保持默认即可；装了多个客户端时必须手动选择。

**④ 游戏语言**：默认为 **简体中文**；English 支持尚在进行中，可能不完全。

**⑤ 优化设置**：根据设备性能调整。

### 3. 任务配置

在实例左侧任务栏选择需要运行的任务，启用任务并配置具体参数。

<img src="assets/usage/usage_3.png" alt="任务配置" width="600">

> 💡 截图为旧版界面，界面已更新，以实际为准。

## 四、启动运行

在以下任一位置点击 **启动** 按钮即可开始运行（再次点击 **停止** 终止）：

- **总览**页实例卡片底部的"启动/停止"按钮；
- 实例工作区"任务总览"页调度器卡片中的"启动/停止"按钮。

任务队列将显示所有启用的任务。

<img src="assets/usage/usage_4.png" alt="任务队列" width="600">

> 💡 截图为旧版界面，界面已更新，以实际为准。

## 五、常见问题

### 连接失败 / 提示 uiautomator2 异常

NKAS 在连接失败时会**自动**为模拟器安装 uiautomator2 / ATX（小黄车图标），通常无需手动操作。

> 💡 如果自动安装失败，可手动在模拟器中安装 `bin/deploy/app-uiautomator.apk` 作为备用手段，安装后重新启动任务即可。
