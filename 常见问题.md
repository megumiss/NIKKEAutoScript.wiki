### 常见问题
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