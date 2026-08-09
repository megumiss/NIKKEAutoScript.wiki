## 常见问题

如果有使用或者遇到其他问题，可以加入 QQ 划水群 823265807 反馈。

如果 `nkas.exe` 打开会出现一个纯白色的窗口，或者只在任务栏托盘中有一个海伦的图标，请查看 [错误处理 - 界面白屏、显示异常](https://github.com/megumiss/NIKKEAutoScript/wiki/Error-Handling.zh-CN)。

**问题索引**

- **使用相关**
  1. 区服限制
  2. 前台限制
  3. PC 端 / 模拟器客户端配置
  4. 启动器变成了竖的
  5. 屏幕选错了
  6. 快捷键
  7. 定时运行 NKAS

### 使用相关

#### 1. 区服限制

NKAS 只区分**客户端**版本，需在「游戏客户端」选项中选对，否则无法正常工作：

- 支持 **国际**（`com.proximabeta.nikke`）与 **港澳台**（`com.gamamobi.nikke`）两个客户端，两者是不同的安装包，不能混用；模拟器上同时装有多个客户端时更要确认选对。
- 游戏启动器与游戏内语言必须设置为 **简体中文**（英文支持尚在进行中，部分功能可能不完全）。
- PC 端两个客户端的启动器进程名不同：国际服为 `nikke_launcher.exe`，港澳台服为 `nikke_launcher_hmt.exe`；开启「自动填充字段」时会按所选客户端自动填写。

详细设置说明见 [PC 端使用指南](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client.zh-CN) 和 [模拟器使用指南](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-Emulator.zh-CN)。

#### 2. 前台限制

PC 端运行脚本时，NKAS 会把游戏窗口切到前台并**接管鼠标**，期间请不要操作电脑：

- 截图方式选择 `PrintWindow` 时，游戏窗口**被遮挡**也能正常截图，不再需要保持前台可见，但鼠标仍会被接管。
- 游戏窗口**被最小化**、系统**锁屏**、或所在会话**注销/未登录**时，脚本无法工作。
- 同一桌面上的多个游戏实例**无法同时运行脚本**（会互相抢占鼠标和前台窗口），多开只能错开时间运行。

需要后台挂机请参考 [后台运行](https://github.com/megumiss/NIKKEAutoScript/wiki/Run-in-Background.zh-CN)（远程多用户桌面、Docker、云手机等方案）。

#### 3. PC 端 / 模拟器客户端配置

1. PC 端请手动选择客户端平台为 `Windows (PC端)`
2. 如果你是模拟器，请填写 Serial

<img src="assets/question/q1.png" alt="报错1" width="600">

#### 4. 启动器变成了竖的

请仔细阅读 **游戏客户端** 这个选项的小字说明。

<img src="assets/question/q15.png" alt="报错15" width="600">

#### 5. 屏幕选错了

检查 PC 端设置中的「多屏幕模式」和「游戏窗口目标屏幕」选项。

<img src="assets/question/q29.png" alt="报错29" width="600">

#### 6. 快捷键

> ⚠️ **重要前提**：快捷键由桌面端程序（`nkas.exe`，Tauri 桌面壳）注册为 **全局快捷键**，只有从桌面端启动 NKAS 时才生效。如果直接用浏览器访问 Web UI（如 `127.0.0.1:12271`），按下 F8-F12 等快捷键不会有任何效果（此时只能手动调用下表中的接口）。

| 快捷键 | 功能 | 对应接口 |
| --- | --- | --- |
| **F8** | 更新 | `POST 127.0.0.1:12271/api/update` |
| **F9** | 启动 | `POST 127.0.0.1:12271/api/{配置文件名称}/start` |
| **F10** | 停止 | `POST 127.0.0.1:12271/api/{配置文件名称}/stop` |
| **F11** | 重启 | `POST 127.0.0.1:12271/api/restart` |
| **Ctrl+F12** | 屏幕旋转 | `POST 127.0.0.1:12271/api/rotate` |

> ⚠️ 使用快捷键时，会对所有配置文件中的实例执行对应的操作（实际调用 `/api/all/start`、`/api/all/stop`）  
> ⚠️ 屏幕旋转（`/api/rotate`）只作用于 **主屏幕**，且行为是 **横竖互换**（横屏变竖屏、竖屏变横屏），而不是固定旋转到某个方向。多屏用户请留意副屏不受影响

**自定义快捷键**：将 `config/shortcuts.template.yaml` 复制并重命名为 `config/shortcuts.yaml`，修改 `config/shortcuts.yaml` 即可自定义快捷键：
- UPDATE: F8, 更新
- START: F9, 启动
- STOP: F10, 停止
- RESTART: F11, 重启
- ROTATE: Ctrl+F12, 屏幕旋转
- DEV_TOOLS: Ctrl+Shift+I, 开发者工具
- REFRESH: Ctrl+R, 刷新
- HARD_REFRESH: Ctrl+Shift+R, 强制刷新

#### 7. 定时运行 NKAS

1. 使用智能插座、来电自启等其他方式设置电脑为自动启动
2. 使用 [在 Windows 中启用自动登录功能](https://learn.microsoft.com/zh-cn/troubleshoot/windows-server/user-profiles-and-logon/turn-on-automatic-logon) 设置开机自动登录
3. 增加 `计划任务` 实现NKAS自动运行
   - 打开系统的 `计划任务程序`
   - 点击界面右侧的 `创建任务`
   - 在常规标签页中填写名称，勾选 `只在用户登录时运行` 和 `使用最高权限运行`  
     <img src="assets/usage/task_1.png" alt="任务配置" width="600">
   - 在触发器标签页中新建触发器，可根据自己情况设置合适的定时时间和周期，建议为每天早上8点以后
   - 配置 `deploy.yaml`：在侧边栏 `系统` 分组中打开 `部署` 页，找到 `Webui` 下的 `Run` 参数并在线修改（修改后需重启生效）；也可以手动修改 `config/deploy.yaml`，在 `Webui` 下添加 `Run` 参数，具体查看 `deploy.template.yaml` 中的说明
   - 在操作标签页中新建操作，选择操作为 `启动程序`，`程序或脚本` 选择路径为脚本解压路径下的 `deploy\launcher\nkas_auto.bat`  
     <img src="assets/usage/task_2.png" alt="任务配置1" width="600">  
     **以下内容废弃**  
     ~~如果需要只启动某一个配置文件下的实例，则需要添加两个参数，第一个为端口，第二个为配置文件名：~~  
     <img src="assets/usage/task_3.png" alt="任务配置2" width="600">
   - 点击确定
