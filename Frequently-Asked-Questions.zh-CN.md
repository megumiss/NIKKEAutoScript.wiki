## 常见问题

如果有使用或者遇到其他问题，可以加入 QQ 划水群 823265807 反馈。

如果 `nkas.exe` 打开会出现一个纯白色的窗口，或者只在任务栏托盘中有一个海伦的图标，请先阅读[安装指南](https://github.com/megumiss/NIKKEAutoScript/wiki/Installation-Guide.zh-CN)。

**问题索引**

- **安装与更新**
  1. 压缩包下错了
  2. `deploy.yaml` 配置报错
  3. 部署配置相关报错
  4. 更新失败
  5. 「源码更新」无法更新
  6. 报错 Unlink / `nkas.exe` 消失
  7. 更新报错无法解决
  8. 安装依赖（pip）报错
  9. 报错 reject by gitee
  10. 弹出 Git 凭据管理器
  11. 其他 Git 相关报错
- **运行与显示**
  12. 报错拒绝访问 / 一直点击启动按钮
  13. 界面白屏、显示异常
  14. 启动器变成了竖的
  15. 勾选管理员启动后窗口一闪而过
  16. 购买商品时报错
  17. 游戏内网络相关报错
- **PC 端设置**
  18. 客户端平台 / Serial 填写
  19. 提示游戏分辨率不正确
  20. 屏幕分辨率不符合要求
  21. 画面颜色异常
  22. 启动器路径相关报错
  23. 找不到游戏窗口
  24. 屏幕选错了
- **旧版本常见问题**：旧版界面与模拟器相关的历史问题（Q1-Q10）

### 安装与更新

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

#### 4. 更新失败

1. 重新执行 `updater.bat`
2. 如果执行没有报错，请直接使用 release 中结尾为 full 的安装包
3. 如果 `nkas.exe`（桌面启动器）已损坏或消失，也可以在更新页使用「启动器更新」修复（仅 1.x 版本可用）

<img src="assets/question/q9.png" alt="报错9" width="600">

#### 5. 更新页的「源码更新」无法更新，或者更新页面显示异常

现版本的更新页分为「源码更新」和「启动器更新」两个区块。此问题具体原因未定位，请尝试：

1. 删除 `.git` 文件夹
2. 执行 `updater.bat`

<img src="assets/question/q11.png" alt="报错11" width="600">

#### 6. 报错 Unlink xxxxxx，或者 `nkas.exe` 消失

1. 手动执行两次 `updater.bat`
2. 如果 `nkas.exe` 已损坏或消失，也可以在更新页使用「启动器更新」修复（仅 1.x 版本可用）

<img src="assets/question/q18.png" alt="报错18" width="600">  

#### 7. 更新相关报错无法解决

1. 重新安装 NKAS
2. 如果只是 `nkas.exe`（桌面启动器）损坏，也可以先在更新页使用「启动器更新」修复（仅 1.x 版本可用）

<img src="assets/question/q19.png" alt="报错19" width="600">

#### 8. 安装依赖（pip）报错

请按以下任一方式处理：

1. 手动执行 `updater.bat`
2. 或者将 `config/deploy.yaml` 中的 `PypiMirror` 改为 `https://pypi.org/simple`（也可在「部署」页修改）

<img src="assets/question/q20.png" alt="报错20" width="600">

#### 9. 脚本报错 reject by gitee

按以下步骤逐一尝试：

1. 换网
2. 更换 `git` 源，将 `config/deploy.yaml` 中 `Repository` 改为 `https://git.megumiss.top/megumiss/NIKKEAutoScript` 或者 `https://github.com/megumiss/NIKKEAutoScript`（也可在「部署」页修改）
3. 关闭自动更新，将 `config/deploy.yaml` 中 `AutoUpdate` 改为 `false`
4. 如果在不受信的网络环境下遇到 SSL 证书校验相关报错，可以将 `config/deploy.yaml` 中 `SSLVerify` 改为 `false`

<img src="assets/question/q30.png" alt="报错30" width="600">

#### 10. 脚本弹窗 Git Credential Manager 或者 CredentialHelperSelector

更换 `git` 源，将 `config/deploy.yaml` 中 `Repository` 改为 `https://git.megumiss.top/megumiss/NIKKEAutoScript` 或者 `https://github.com/megumiss/NIKKEAutoScript`（也可在「部署」页修改）。

<img src="assets/question/q31.png" alt="报错31" width="600">  
<img src="assets/question/q32.png" alt="报错32" width="600">  

#### 11. 其他 Git 相关报错

打开脚本路径下的 `\toolkit\Git\git-bash.exe`，执行下图中第二个红框的命令。

<img src="assets/question/q28.png" alt="报错28" width="600">

### 运行与显示

#### 12. 报错拒绝访问，或者一直在点击启动器的启动按钮

必须使用管理员权限打开 NKAS。

报错拒绝访问：  
<img src="assets/question/q3.png" alt="报错3" width="600">  

一直在点击启动器的启动按钮：  
<img src="assets/question/q12.png" alt="报错12" width="600">

#### 13. 界面白屏/显示异常

按以下步骤逐一尝试：

1. 使用 Ctrl+R 刷新
2. 重新打开 `nkas.exe`
3. 重装 NKAS 或者重启电脑
4. 也可以尝试将 `config/deploy.yaml` 中 `Webui.HardwareAcceleration` 改为 `false` 关闭硬件加速，然后重启桌面壳（也可在「部署」页修改）

<img src="assets/question/q13.png" alt="报错13" width="600">  
<img src="assets/question/q14.png" alt="报错14" width="600">  

#### 14. 启动器变成了竖的

请仔细阅读 **游戏客户端** 这个选项的小字说明。

<img src="assets/question/q15.png" alt="报错15" width="600">

#### 15. 勾选管理员启动后窗口一闪而过，不勾选能正常打开

系统用户是 Administrator 时应该不用勾选管理员启动，也有可能是因为解压路径在 C 盘。

（此问题暂无截图）

#### 16. 在购买商品时有如下报错

请检查商店购买物品填写正确。

<img src="assets/question/q10.png" alt="报错10" width="600">

#### 17. 出现下图所示报错

可能是加速器的问题。

<img src="assets/question/q24.png" alt="报错24" width="600">

### PC 端设置

以下问题参考[PC 端使用指南](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client.zh-CN)。

#### 18. PC 端 / 模拟器客户端配置

1. PC 端请手动选择客户端平台为 `Windows (PC端)`
2. 如果你是模拟器，请填写 Serial

<img src="assets/question/q1.png" alt="报错1" width="600">

#### 19. 提示游戏分辨率不正确

1. PC 端设置中开启 `游戏分辨率设置兼容模式`
2. 关闭游戏图标右键属性中的兼容模式

<img src="assets/question/q2.png" alt="报错2" width="600">
<img src="assets/question/q26.png" alt="报错26" width="600">

#### 20. 屏幕分辨率不符合要求

参考 [PC 端使用指南](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client.zh-CN) 解决。

1080p 屏幕用户可以开启「旋转屏幕」选项：点击启动时屏幕会旋转为竖屏以满足竖向分辨率要求，任务结束后会自动恢复横屏，也可以使用快捷键 Ctrl+F12 手动旋转回横屏。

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

#### 24. 屏幕选错了

检查 PC 端设置中的「多屏幕模式」和「游戏窗口目标屏幕」选项。

<img src="assets/question/q29.png" alt="报错29" width="600">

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
