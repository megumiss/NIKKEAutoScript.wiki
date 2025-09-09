## 使用 NKAS - 模拟器

### 使用x86模拟器大概率会被检测并禁止登录建议使用PC端，arm版模拟器/redroid暂时不受影响

## 模拟器配置

### 安装推荐模拟器
- **MuMu5.0** 或 **MuMu12**
- **蓝叠5国际版** (Android 13)

### 安装 uiautomator2
1. 在模拟器中安装 `bin/deploy/app-uiautomator.apk`
2. 安装后会在模拟器中看到 **ATX** 应用（小黄车图标）

### 设置模拟器分辨率
- 分辨率：`720x1280`
- DPI：`240`

  <img src="../assets/usage/emulator_1.png" alt="分辨率设置" width="600">

### 特定模拟器配置

- **蓝叠/雷电模拟器**：需在设置中开启 ADB

  <img src="../assets/usage/emulator_2.png" alt="ADB设置" width="600">

- **MuMu5.0/MuMu12**：需关闭保活功能

  <img src="../assets/usage/emulator_mumu_1.png" alt="MuMu设置" width="600">

### 游戏设置建议
- 确保安装正确的 NIKKE 客户端（国际服/港澳台服不同）
- 游戏客户端语言必须设置为 **简体中文**
- 游戏内推荐设置：

  <img src="../assets/usage/game_setting1.png" alt="游戏设置1" width="300">
  <img src="../assets/usage/game_setting2.png" alt="游戏设置2" width="300">
  <img src="../assets/usage/game_setting3.png" alt="游戏设置3" width="300">
  <img src="../assets/usage/game_setting4.png" alt="游戏设置4" width="300">

> ⚠️ **重要**：**光晕效果**和**颜色分级**必须打开，如果你的游戏设置中没有这两项，请尝试重装游戏、新建模拟器。

## 配置 NKAS

### 基本设置
1. 在 NKAS 侧边栏点击设置图标
2. 配置以下关键参数：
   - **模拟器 Serial**：模拟器的设备标识
   - **游戏内服务器**：选择对应的游戏服务器
   - **优化设置**：根据设备性能调整

> 💡 **MuMu 用户注意**：  
> Serial 可在 MuMu 多开管理器右上角的设置中心（MuMu5.0）或者ADB（MuMu12）找到：
> 
> <img src="../assets/usage/emulator_mumu_2.png" alt="MuMu5.0 Serial" width="600">
> <img src="../assets/usage/emulator_mumu_3.png" alt="MuMu12 Serial" width="600">

### 任务配置
1. 在侧边栏选择需要运行的任务
2. 启用任务并配置具体参数

   <img src="../assets/usage/usage_3.png" alt="任务配置" width="600">

### 启动任务
1. 点击侧边栏顶部的"开始"按钮
2. 任务队列将显示所有启用的任务

   <img src="../assets/usage/usage_4.png" alt="任务队列" width="600">