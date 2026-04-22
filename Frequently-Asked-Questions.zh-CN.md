## 常见问题

### 如果 `nkas.exe` 打开会出现一个纯白色的窗口，或者只在任务栏托盘中有一个海伦的图标，请先阅读安装教程

#### 1. 压缩包下错了，请先阅读安装教程
<img src="assets/question/q6.png" alt="报错6" width="600">

#### 2. `config/deploy.yaml` 改错/没改，请仔细阅读安装教程-编辑安装配置
<img src="assets/question/q7.png" alt="报错7" width="600">  
<img src="assets/question/q17.png" alt="报错16" width="600">  
<img src="assets/question/q27.png" alt="报错27" width="600">  

#### 3. PC端请手动选择客户端平台为 `Windows`，如果你是模拟器，请填写Serial
<img src="assets/question/q1.png" alt="报错1" width="600">

#### 4. PC端设置中开启 `游戏分辨率设置兼容模式`，关闭游戏图标右键属性中的兼容模式
<img src="assets/question/q2.png" alt="报错2" width="600">
<img src="assets/question/q26.png" alt="报错26" width="600">

#### 5. 必须使用管理员打开NKAS
报错拒绝访问  
<img src="assets/question/q3.png" alt="报错3" width="600">  
或者一直在点击启动器的启动按钮  
<img src="assets/question/q12.png" alt="报错12" width="600">

#### 6. 填写正确的启动器路径
<img src="assets/question/q4.png" alt="报错4" width="600">

#### 7. 屏幕分辨率不符合要求，参考PC端使用指南解决
<img src="assets/question/q5.png" alt="报错5" width="600">  
<img src="assets/question/q25.png" alt="报错25" width="600">  

#### 8. 游戏设置未更改/关闭自动HDR选项未开启，或者各种软件设置导致了颜色变化，参考PC端使用指南-游戏设置建议
<img src="assets/question/q8.png" alt="报错8" width="600">

#### 9. 重新执行update.bat，如果执行没有报错，请直接使用release中结尾为full的安装包
<img src="assets/question/q9.png" alt="报错9" width="600">

#### 10. 在购买商品时有如下报错，请检查商店购买物品填写正确
<img src="assets/question/q10.png" alt="报错10" width="600">

#### 11. 无法使用主页中的更新按钮更新，或者更新页面像下面的样子，具体原因未定位，请尝试删除.git文件夹后执行uoppdater.bat
<img src="assets/question/q11.png" alt="报错11" width="600">

#### 12. 使用ctrl+r刷新、重新打开nkas.exe、重装nkas或者重启电脑
<img src="assets/question/q13.png" alt="报错13" width="600">  
<img src="assets/question/q14.png" alt="报错14" width="600">  

#### 13. 启动器变成了竖的，仔细阅读 **游戏客户端** 这个选项的小字
<img src="assets/question/q15.png" alt="报错15" width="600">

#### 14. 系统用户是Administrator应该不用勾选管理员启动，也有可能是因为解压路径在C盘
勾选管理员启动时，窗口一闪而过没反应，不勾选能正常打开  
没有图片  

#### 15. 参考 安装教程-编辑安装配置 修改 `config/deploy.yaml`
<img src="assets/question/q16.png" alt="报错16" width="600">

#### 16. 手动执行两次 `updater.bat`
报错Unlink xxxxxx  
<img src="assets/question/q18.png" alt="报错18" width="600">  
或者nkas.exe消失  

#### 17. 重新安装NKAS
<img src="assets/question/q19.png" alt="报错19" width="600">

#### 17. 手动执行 `updater.bat` 或者 修改 `config/deploy.yaml` 中的 `PypiMirror` 为 `https://pypi.org/simple`
<img src="assets/question/q20.png" alt="报错20" width="600">

#### 18. 启动器路径/游戏路径/窗口进程或者标题填错了
<img src="assets/question/q21.png" alt="报错21" width="600">  
<img src="assets/question/q22.png" alt="报错22" width="600">  
<img src="assets/question/q23.png" alt="报错23" width="600">  

#### 19. 可能是加速器的问题
<img src="assets/question/q24.png" alt="报错24" width="600">

#### 20. 打开脚本路径下的 `\toolkit\Git\git-bash.exe`，执行第二个红框的命令
<img src="assets/question/q28.png" alt="报错28" width="600">

#### 21. 屏幕选错了
<img src="assets/question/q29.png" alt="报错29" width="600">

#### 22. 脚本报错reject by gitee
1. 换网
2. 更换`git`源，将`config/deploy.yaml`中`Repository`改为`https://git.megumiss.top/megumiss/NIKKEAutoScript`或者`https://github.com/megumiss/NIKKEAutoScript`
3. 关闭自动更新，将`config/deploy.yaml`中`AutoUpdate`改为`false`
<img src="assets/question/q30.png" alt="报错30" width="600">

#### 22. 脚本弹窗 Git Credential Manager 或者 CredentialHelperSelector
更换`git`源，将`config/deploy.yaml`中`Repository`改为`https://git.megumiss.top/megumiss/NIKKEAutoScript`或者`https://github.com/megumiss/NIKKEAutoScript`  
<img src="assets/question/q31.png" alt="报错31" width="600">  
<img src="assets/question/q32.png" alt="报错32" width="600">  

---

### 旧版本常见问题
#### Q0：如果有使用或者遇到其他问题可以加入qq划水群 823265807 反馈

#### Q1：运行NikkeAutoScript.exe提示'Failed to load resource'
**A1**：可能是运行`updater.bat`时，没有完全更新成功，可以尝试重新解压后再次运行`updater.bat`

#### Q2：主程序没有内容，只有顶部栏
**A2**：可能是缺失了某个依赖，可以通过CMD手动安装requirements.txt中的依赖：  
`.\toolkit\python.exe -m pip install -r requirements.txt -i  https://pypi.org/simple`

#### Q3：updater.bat在运行后一闪而过
**A3**：这应该是无法访问Github时会出现的情况，可以在`config/deploy.yaml`的GitProxy字段中填写代理，或者更改hosts等

#### Q4：在咨询任务中，无法咨询任何NIKKE
**A4**：请检查NIKKE的画质设置，确保选项拥有'光晕效果'和'颜色分级'两个选项，以及在游戏中收藏了想咨询的NIKKE

#### Q5：在运行某个任务时，没有正确点击
**A5**：可能是模拟器的分辨率为`1280 * 720`，但在运行NIKKE时是以竖屏运行的，这样会导致点击到错误位置，请设置为`720 * 1280`后，再次尝试

#### Q6：更新界面只有None
**A6**：这是因为没有初始化Git，请运行`updater.bat`

#### Q7：主程序更新时，一直在转圈圈
**A7**：同A3

#### Q8：运行调度器时出现'BaseError: /data/app/com.proximabeta.nikke-.......apk: no such file or directory'
**A8**：这是因为模拟器的NIKKE是通过Google Play下载的，可以卸载后在QooApp下载，可以解决这个问题

#### Q9：进入付费商店时，提示'网络异常，读取商店结账资讯失败'
**A9**：这很可能是因为模拟器的Google Play未登录账号，可以登录账号后再尝试

#### Q10：运行调度器时出现'FileNotFoundError: C:\Users\......\ch_PP-OCRv4_det_infer.onnx does not exists.'
**A10**：将`bin\deploy\ch_PP-OCRv4_det_infer.onnx`复制到报错的路径