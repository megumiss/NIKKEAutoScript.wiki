## 常见问题

如果有使用或者遇到其他问题，可以加入 QQ 划水群 823265807 反馈。

**问题索引**

1. 国服能用吗
2. 能后台运行吗
3. 怎么设置快捷键
4. 脚本打开后自动启动
5. 定时运行 NKAS
6. 多开时如何顺序执行

### 使用相关

#### 1. 国服能用吗

不支持

只支持 **国际** 与 **港澳台** 两个客户端

#### 2. 能后台运行吗

可以。PC 端已支持后台模式，详见 [PC客户端使用指南 - 控制方案](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client.zh-CN#控制方案)。

如需锁屏挂机或完全独立的挂机会话，请参考 [后台运行](https://github.com/megumiss/NIKKEAutoScript/wiki/Run-in-Background.zh-CN)（远程多用户桌面、Docker、云手机等）。

#### 3. 怎么设置快捷键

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

#### 4. 脚本打开后自动启动

在侧边栏 `系统` 分组中打开 `部署` 页，在界面上找到 `Webui` 下的 `Run` 参数并修改（修改后需重启生效）

#### 5. 定时运行 NKAS

1. 使用智能插座、来电自启等其他方式设置电脑为自动启动
2. 使用 [在 Windows 中启用自动登录功能](https://learn.microsoft.com/zh-cn/troubleshoot/windows-server/user-profiles-and-logon/turn-on-automatic-logon) 设置开机自动登录
3. 增加 `计划任务` 实现NKAS自动运行
   - 打开系统的 `计划任务程序`
   - 点击界面右侧的 `创建任务`
   - 在常规标签页中填写名称，勾选 `只在用户登录时运行` 和 `使用最高权限运行`  
     <img src="assets/usage/task_1.png" alt="任务配置" width="600">
   - 在触发器标签页中新建触发器，可根据自己情况设置合适的定时时间和周期，建议为每天早上8点以后
   - 在侧边栏 `系统` 分组中打开 `部署` 页，在界面上找到 `Webui` 下的 `Run` 参数并修改（修改后需重启生效）
   - 在操作标签页中新建操作，选择操作为 `启动程序`，`程序或脚本` 选择路径为脚本解压路径下的 `deploy\launcher\nkas_auto.bat`  
     <img src="assets/usage/task_2.png" alt="任务配置1" width="600">  
     **以下内容废弃**  
     ~~如果需要只启动某一个配置文件下的实例，则需要添加两个参数，第一个为端口，第二个为配置文件名：~~  
     <img src="assets/usage/task_3.png" alt="任务配置2" width="600">
   - 点击确定

#### 6. 多开时如何顺序执行

在侧边栏 `系统` 分组中打开 `部署` 页，找到 `Serial` 分组：

1. 开启 `SerialEnable`，启用多实例顺序执行。
2. 在 `SerialGroup` 中添加需要顺序执行的实例，使用 `‹` / `›` 调整顺序。列表顺序就是执行顺序，例如 `nkas > nkas2`。
3. 按需设置 `SerialOnError`：实例出错停止后，默认 `skip`（跳过并继续）会跳过该实例并继续下一个；也可选择停止整个串行执行或稍后重试一次。
