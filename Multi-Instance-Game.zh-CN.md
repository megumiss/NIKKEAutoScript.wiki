## 游戏多开

### 确认数据目录状态
1. 打开游戏安装目录，确认 `Unity` 文件夹的大小，如果大小和下图差不多，可以直接查看 **复制启动器**
   <img src="assets/multi/floder_1.png" alt="资源文件" width="400">

### 迁移资源文件
如果游戏安装得较早，或者手动迁移过资源目录，第一步中的资源目录大小应该非常小，这时候需要重新迁移  

1. 删除安装目录下的资源文件夹 `Unity`  
   <img src="assets/multi/floder_2.png" alt="资源文件" width="600">  
2. 打开启动器设置  
   <img src="assets/multi/launcher_1.png" alt="启动器1" width="600">  
3. 打开游戏资源管理  
   <img src="assets/multi/launcher_2.png" alt="启动器2" width="600">  
4. 点击选择该目录，然后点击迁移，等待迁移完成  
   <img src="assets/multi/launcher_3.png" alt="启动器3" width="600">  

### 复制启动器
只需复制启动器目录即可实现多开，每个启动器之间账号独立存储，不会影响

1. 复制下图中的文件夹到一个新的目录中，比如 `NIKKE2`  
   <img src="assets/multi/floder_3.png" alt="复制启动器" width="600">  
2. 打开 `Launcher` 目录，将启动器exe重命名，比如 `nikke_launcher2.exe`  
   <img src="assets/multi/floder_4.png" alt="重命名启动器" width="600">  
3. 打开新的启动器后，设置中的资源文件夹路径还是原始安装路径即为成功
