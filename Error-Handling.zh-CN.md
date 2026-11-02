## 报错排查

安装、更新、运行过程中各类报错的排查方法。遇到其他问题可以加入 QQ 划水群 823265807 反馈。

**问题索引**

- **1.x版本报错排查**：1.x 桌面端（Tauri 2 启动器）特有错误
  1. 系统通知：`git remote add origin` 失败
- **错误相关**：通用
  1. 压缩包下错了
  2. `deploy.yaml` 配置报错
  3. 部署配置相关报错
  4. 杀毒软件报毒 `nkas.exe`
  5. `updater.bat` 安装报错
  6. 更新失败
  7. 「源码更新」无法更新
  8. 报错 Unlink / `nkas.exe` 消失
  9. 更新报错无法解决
  10. 安装依赖（pip）报错
  11. 报错 reject by gitee
  12. 弹出 Git 凭据管理器
  13. 其他 Git 相关报错
  14. 报错拒绝访问 / 一直点击启动按钮
  15. 界面白屏、显示异常
  16. 勾选管理员启动后窗口一闪而过
  17. 购买商品时报错
  18. 游戏内网络相关报错
  19. 提示游戏分辨率不正确
  20. 屏幕分辨率不符合要求
  21. 画面颜色异常
  22. 启动器路径相关报错
  23. 找不到游戏窗口
  24. PC 端 / 模拟器客户端配置
  25. 启动器变成了竖的
  26. 屏幕选错了
- **旧版本常见问题**：旧版界面与模拟器相关的历史问题（Q1-Q10）

### 1.x版本报错排查

1.x 的常见报错。

#### 1. 系统通知：`git remote add origin` 失败

"启动器更新"或自动更新过程中弹出系统通知，提示 `git remote add origin ...` 失败（exit code 128）。常见原因是 `源码仓库地址` 不可访问、SSL 证书校验失败，或 `.git` 目录已损坏。  

<img src="assets/question/nq1.png" alt="1.x版本报错1" width="600">

按以下步骤依次排查：

1. 修改 `部署` - `Git` - `Repository` 中的仓库地址
2. 关闭加速器 / 关闭vpn / 关闭host修改工具 / 更换网络
3. 在命令行中执行：
    ```
    git config --global --unset http.proxy
    git config --global --unset https.proxy
    ```
4. 删除仓库根目录下的 `.git` 文件夹
5. 在不受信的网络环境下遇到证书校验失败时，将 `部署` - `Git` - `SSLVerify` 的开关关闭。


### 错误相关

#### 1. 压缩包下错了

请先阅读[安装指南](https://github.com/megumiss/NIKKEAutoScript/wiki/Installation-Guide.zh-CN)，下载正确的安装包。

<img src="assets/question/q6.png" alt="报错6" width="600">

#### 2. 报错提示 `config/deploy.yaml` 配置问题

`config/deploy.yaml` 改错或没改，请按以下任一方式修正：

1. 仔细阅读[安装指南](https://github.com/megumiss/NIKKEAutoScript/wiki/Installation-Guide.zh-CN)-编辑安装配置，修改 `config/deploy.yaml`
2. 也可以直接在 Web UI 的「部署」页修改部署配置（修改后需重启生效），避免手动编辑 YAML 出错

<img src="assets/question/q7.png" alt="报错7" width="600">  
<img src="assets/question/q17.png" alt="报错16" width="600">  
<img src="assets/question/q27.png" alt="报错27" width="600">  

#### 3. 部署配置相关报错

请按以下任一方式修正：

1. 参考[安装指南](https://github.com/megumiss/NIKKEAutoScript/wiki/Installation-Guide.zh-CN)-编辑安装配置，修改 `config/deploy.yaml`
2. 也可以直接在 Web UI 的「部署」页修改

<img src="assets/question/q16.png" alt="报错16" width="600">

#### 4. 杀毒软件报毒 `nkas.exe`

属误报，放心加白名单即可。`nkas.exe` 是 Rust 编译的 Tauri 2 桌面端程序，未做商业代码签名，容易被误判。将 `nkas.exe` 或程序目录加入杀毒软件白名单；仍被拦截可暂时关闭实时监控后重试。

#### 5. `updater.bat` 安装报错

国内用户最常见的原因是**未配置国内源**。检查 `config/deploy.yaml` 的国内源配置（见[安装指南](https://github.com/megumiss/NIKKEAutoScript/wiki/Installation-Guide.zh-CN)-基本配置），再重新运行 `updater.bat`。

<img src="assets/install/install_error1.png" alt="安装错误示例1" width="600">

<img src="assets/install/install_error2.png" alt="安装错误示例2" width="600">

#### 6. 更新失败

1. 重新执行 `updater.bat`
2. 如果执行没有报错，请直接使用 release 中结尾为 full 的安装包
3. 如果 `nkas.exe`（桌面启动器）已损坏或消失，也可以在更新页使用「启动器更新」修复（仅 1.x 版本可用）

<img src="assets/question/q9.png" alt="报错9" width="600">

#### 7. 更新页的「源码更新」无法更新，或者更新页面显示异常

现版本的更新页分为「源码更新」和「启动器更新」两个区块。此问题具体原因未定位，请尝试：

1. 删除 `.git` 文件夹
2. 执行 `updater.bat`

<img src="assets/question/q11.png" alt="报错11" width="600">

#### 8. 报错 Unlink xxxxxx，或者 `nkas.exe` 消失

1. 手动执行两次 `updater.bat`
2. 如果 `nkas.exe` 已损坏或消失，也可以在更新页使用「启动器更新」修复（仅 1.x 版本可用）

<img src="assets/question/q18.png" alt="报错18" width="600">  

#### 9. 更新相关报错无法解决

1. 重新安装 NKAS
2. 如果只是 `nkas.exe`（桌面启动器）损坏，也可以先在更新页使用「启动器更新」修复（仅 1.x 版本可用）

<img src="assets/question/q19.png" alt="报错19" width="600">

#### 10. 安装依赖（pip）报错

报 `No matching distribution found for XXX` 或包下载超时，请按以下方式处理：

1. 重新运行 `updater.bat`
2. 仍失败则在 `config/deploy.yaml` 中把 `PypiMirror` 换成其他镜像（也可在「部署」页修改）：

| 镜像源 | 地址 |
|--------|------|
| PyPI 官方 | `https://pypi.org/simple` |
| 阿里源 | `https://mirrors.aliyun.com/pypi/simple/` |
| 清华源 | `https://pypi.tuna.tsinghua.edu.cn/simple` |
| 豆瓣源 | `https://pypi.douban.com/simple/` |

> ⚠️ 清华源可能因大量下载阻断请求（显示"尊敬的访问者"），此时请切换至阿里源。

<img src="assets/question/q20.png" alt="报错20" width="600">

#### 11. 脚本报错 reject by gitee

按以下步骤逐一尝试：

1. 换网
2. 更换 `git` 源，将 `config/deploy.yaml` 中 `Repository` 改为 `https://git.megumiss.top/megumiss/NIKKEAutoScript` 或者 `https://github.com/megumiss/NIKKEAutoScript`（也可在「部署」页修改）
3. 关闭自动更新，将 `config/deploy.yaml` 中 `AutoUpdate` 改为 `false`
4. 如果在不受信的网络环境下遇到 SSL 证书校验相关报错，可以将 `config/deploy.yaml` 中 `SSLVerify` 改为 `false`

<img src="assets/question/q30.png" alt="报错30" width="600">

#### 12. 脚本弹窗 Git Credential Manager 或者 CredentialHelperSelector

更换 `git` 源，将 `config/deploy.yaml` 中 `Repository` 改为 `https://git.megumiss.top/megumiss/NIKKEAutoScript` 或者 `https://github.com/megumiss/NIKKEAutoScript`（也可在「部署」页修改）。

<img src="assets/question/q31.png" alt="报错31" width="600">  
<img src="assets/question/q32.png" alt="报错32" width="600">  

#### 13. 其他 Git 相关报错

打开脚本路径下的 `\toolkit\Git\git-bash.exe`，执行下图中第二个红框的命令。

<img src="assets/question/q28.png" alt="报错28" width="600">

#### 14. 报错拒绝访问，或者一直在点击启动器的启动按钮

必须使用管理员权限打开 NKAS。

报错拒绝访问：  
<img src="assets/question/q3.png" alt="报错3" width="600">  

一直在点击启动器的启动按钮：  
<img src="assets/question/q12.png" alt="报错12" width="600">

#### 15. 界面白屏、显示异常

最常见的原因是缺少 **WebView2 Runtime**（NKAS 界面依赖它渲染），请按优先级依次排查：

<img src="assets/install/install_white.png" alt="白屏问题示例" width="600">

1. 前往 [微软官网](https://developer.microsoft.com/microsoft-edge/webview2/) 下载安装或修复 WebView2 Runtime（Windows 11 一般已预装）。
2. **清除 WebView2 缓存**：完全退出 NKAS（包括托盘图标），删除目录 `%LOCALAPPDATA%\com.megumiss.nkas\EBWebView`（即 `C:\Users\你的用户名\AppData\Local\com.megumiss.nkas\EBWebView`），再重新启动。浏览器直连白屏的同理，用 `Ctrl+F5` 强刷或清除 `127.0.0.1` 的站点数据。
   > 典型场景：某些软件会把注册表中 `.js` 文件的类型改成 `text/plain`，导致界面脚本被内核拒绝执行并**缓存住这个坏结果**——此时日志里能看到资源请求全部返回 304，但页面始终白屏。删缓存可强制重新加载；若删缓存后仍复发，请用**管理员权限**的 PowerShell 执行 `reg add "HKLM\SOFTWARE\Classes\.js" /v "Content Type" /t REG_SZ /d "text/javascript" /f` 修复注册表后重启电脑（新版本已在代码内规避此问题）。
3. 确认项目在**纯英文路径**下。
4. 多次 `Ctrl+R` 刷新界面，或重新打开 `nkas.exe`。
5. 修改 `deploy.yaml` 中的 `HardwareAcceleration`（切换硬件加速开关）后重启桌面端。
6. 界面显示比例异常或模糊时，修改 `DpiScaling` 后重启桌面端。
7. 打开系统终端或 PowerShell 执行 `netsh winsock reset`，并重启电脑。
8. 将 `WebuiHost` 改为 `127.0.0.1`，或将 `WebuiPort` 改为其他端口。
9. 确认 `updater.bat` 执行成功无报错；必要时更换 pip 源后重新执行。
10. 使用了固定 IP 或 DNS 的，尝试更改后重试。
11. 以上均无效时：重装 NKAS、将 `EnableReload` 设为 `false`（旧版本遗留机制，与白屏无直接关联，仅作最后尝试），或参考 [Issue #876](https://github.com/LmeSzinc/AzurLaneAutoScript/issues/876#issuecomment-1011963386)（未测试）。

其他显示异常示例：

<img src="assets/question/q13.png" alt="报错13" width="600">  
<img src="assets/question/q14.png" alt="报错14" width="600">  

#### 16. 勾选管理员启动后窗口一闪而过，不勾选能正常打开

系统用户是 Administrator 时应该不用勾选管理员启动，也有可能是因为解压路径在 C 盘。

（此问题暂无截图）

#### 17. 在购买商品时有如下报错

请检查商店购买物品填写正确。

<img src="assets/question/q10.png" alt="报错10" width="600">

#### 18. 出现下图所示报错

可能是加速器的问题。

<img src="assets/question/q24.png" alt="报错24" width="600">

#### 19. 提示游戏分辨率不正确

1. PC 端设置中开启 `游戏分辨率设置兼容模式`
2. 关闭游戏图标右键属性中的兼容模式

<img src="assets/question/q2.png" alt="报错2" width="600">
<img src="assets/question/q26.png" alt="报错26" width="600">

#### 20. 屏幕分辨率不符合要求

参考 [PC 端使用指南](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client.zh-CN) 解决。

1080p 屏幕用户可以开启「旋转屏幕」选项：点击启动时屏幕会旋转为竖屏以满足竖向分辨率要求，任务结束后会自动恢复横屏，也可以使用快捷键 Ctrl+F12 手动旋转回横屏。推荐使用 VDD 虚拟屏幕方案（见上述使用指南），主屏不受影响且任务结束后可自动关闭虚拟屏。

<img src="assets/question/q5.png" alt="报错5" width="600">  
<img src="assets/question/q25.png" alt="报错25" width="600">  

#### 21. 画面颜色异常

游戏设置未更改、关闭自动HDR选项未开启，或者各种软件设置导致了颜色变化，请参考 PC 端使用指南-游戏设置建议排查。

<img src="assets/question/q8.png" alt="报错8" width="600">

#### 22. 启动器路径相关报错

请填写正确的启动器路径。

<img src="assets/question/q4.png" alt="报错4" width="600">

#### 23. 找不到游戏窗口

启动器路径 / 游戏路径 / 窗口进程或者标题填错了，请逐一检查。

<img src="assets/question/q21.png" alt="报错21" width="600">  
<img src="assets/question/q22.png" alt="报错22" width="600">  
<img src="assets/question/q23.png" alt="报错23" width="600">  

#### 24. PC 端 / 模拟器客户端配置

1. PC 端请手动选择客户端平台为 `Windows (PC端)`
2. 如果你是模拟器，请填写 Serial

<img src="assets/question/q1.png" alt="报错1" width="600">

#### 25. 启动器变成了竖的

请仔细阅读 **游戏客户端** 这个选项的小字说明。

<img src="assets/question/q15.png" alt="报错15" width="600">

#### 26. 屏幕选错了

检查 PC 端设置中的「多屏幕模式」和「游戏窗口目标屏幕」选项。

<img src="assets/question/q29.png" alt="报错29" width="600">

#### 27. 虚拟屏幕驱动未安装

点击启动时弹出「虚拟屏幕驱动未安装」提示：当前实例开启了 `启用VDD虚拟屏幕` 且 `自动管理VDD屏幕` 为开启状态，脚本需要自己启用虚拟屏，但没有检测到对应的虚拟屏驱动。

按 `虚拟屏幕类型` 安装对应的驱动：

1. `ParsecVDD`（默认）：安装官方 [ParsecVDD 驱动](https://github.com/nomi-san/parsec-vdd/releases)（`ParsecVDisplay-v0.45-setup.exe`），不需要管理员权限；安装完成后右键任务栏的 ParsecDisplay 图标，**取消勾选 `选项 → 开机启动`，再点击 `退出`**
2. `MttVDD`：安装 [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver/releases)（`Virtual.Display.Driver-vxx.xx.xx-setup-x64.exe`），安装后打开系统显示设置，选择出现的新屏幕并将其分辨率设为 1920x1080 竖屏，且 NKAS 需以管理员身份运行

如果暂时不想安装驱动，也可以在任务设置的 `虚拟屏幕` 分组（提示中显示为「虚拟屏幕(VDD)」）中关闭 `自动管理VDD屏幕`，改为自行准备满足分辨率要求的屏幕后重试。

#### 28. 虚拟鼠标驱动未安装

点击启动时弹出「虚拟鼠标驱动未安装」提示：当前实例的 `鼠标控制方案` 为 `driver`，该方案依赖虚拟鼠标驱动，驱动缺失时启动后所有点击 / 滑动都会失败，因此在启动前就被拦下。

处置方式：

1. 前往 `常用工具` 页的 `虚拟鼠标驱动` 卡片点击安装
2. 若驱动包仍在，NKAS 会先自动重装一次（重启后设备可能变隐藏，重装即可重建），仍然失败说明驱动包也已缺失，需要重新安装
3. 也可以改用 GHUB 作为替代，或者将 `鼠标控制方案` 改回 `pyautogui` / `postmessage`

> ⚠️ 安装 / 卸载虚拟鼠标驱动前需先停止所有使用 `driver` 方案的实例，否则 Windows 会因实例持有的设备句柄而拒绝移除设备。

---

### 旧版本常见问题

以下条目中，涉及旧版界面的（Q1、Q2、Q6、Q7）仅适用于已移除的旧版本界面（pywebio 时代），新版本已不再适用，仅供参考；其余为游戏/模拟器相关问题，新版本同样可能遇到。

#### Q1：运行 NikkeAutoScript.exe 提示 'Failed to load resource'

可能是运行 `updater.bat` 时，没有完全更新成功，可以尝试重新解压后再次运行 `updater.bat`。

#### Q2：主程序没有内容，只有顶部栏

可能是缺失了某个依赖，可以通过 CMD 手动安装 requirements.txt 中的依赖：  
`.\toolkit\python.exe -m pip install -r requirements.txt -i https://pypi.org/simple`

#### Q3：updater.bat 在运行后一闪而过

这应该是无法访问 Github 时会出现的情况，可以在 `config/deploy.yaml` 的 `GitProxy` 字段中填写代理，或者更改 hosts 等。

#### Q4：在咨询任务中，无法咨询任何 NIKKE

请检查 NIKKE 的画质设置，确保选项拥有'光晕效果'和'颜色分级'两个选项，以及在游戏中收藏了想咨询的 NIKKE。

#### Q5：在运行某个任务时，没有正确点击

可能是模拟器的分辨率为 `1280 * 720`，但在运行 NIKKE 时是以竖屏运行的，这样会导致点击到错误位置，请设置为 `720 * 1280` 后，再次尝试。

#### Q6：更新界面只有 None

这是因为没有初始化 Git，请运行 `updater.bat`。

#### Q7：主程序更新时，一直在转圈圈

同 Q3。

#### Q8：运行调度器时出现 'BaseError: /data/app/com.proximabeta.nikke-.......apk: no such file or directory'

这是因为模拟器的 NIKKE 是通过 Google Play 下载的，可以卸载后在 QooApp 下载，可以解决这个问题。

#### Q9：进入付费商店时，提示'网络异常，读取商店结账资讯失败'

这很可能是因为模拟器的 Google Play 未登录账号，可以登录账号后再尝试。

#### Q10：运行调度器时提示 OCR 模型文件不存在（如 'FileNotFoundError: ...ch_PP-OCRv4_det_infer.onnx does not exists.'）

旧版本的处置方法是将 `bin\deploy\ch_PP-OCRv4_det_infer.onnx` 复制到报错路径，该方法已不适用：当前版本 OCR 已更换为 PP-OCRv5 模型，模型文件位于 `bin\paddleocr\` 目录。如遇模型文件缺失报错，请重新运行 `updater.bat` 补全依赖，或检查 `bin\paddleocr\` 模型目录是否完整。
