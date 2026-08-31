## 游戏多开

> ⚠️ **已失效**：下文所述的多开方法（迁移 Unity 资源目录、复制 `Launcher` / `NIKKE` / `sail_files` 文件夹、重命名启动器 exe）**已失效**，不再适用于当前版本，以下内容仅供参考。
>
> **当前要求**：必须将游戏目录**完全隔离**才能运行两个游戏窗口——即每个游戏实例需要一套完全独立的游戏安装目录（包含各自完整的 `Launcher`、`NIKKE`、`sail_files` 及资源文件），不能共享或复用同一份游戏目录 / 资源目录，否则第二个游戏窗口无法正常启动。

本页介绍如何在同一台电脑上多开 NIKKE PC 客户端：迁移 Unity 资源目录、复制启动器目录、重命名启动器 exe，以及多开后在 NKAS 脚本侧的对应配置。

整体流程：

1. 确认数据目录状态（必要时先迁移资源文件）
2. 复制 `Launcher`、`NIKKE`、`sail_files` 三个文件夹到新目录
3. 重命名新目录中的启动器 exe
4. 在 NKAS 中为第二个实例新建配置并修改「PC客户端」设置

> **注意**：不同客户端的原始启动器 exe 名称不同。国际服为 `nikke_launcher.exe`，港澳台服为 `nikke_launcher_hmt.exe`。下文以国际服 `nikke_launcher.exe` 为例，港澳台服请对应替换为 `nikke_launcher_hmt.exe`。

### 1. 确认数据目录状态

1. 打开游戏安装目录，确认 `Unity` 文件夹的大小，如果大小和下图差不多，可以直接跳到 **复制启动器** 一节；如果明显偏小，先看下一节 **迁移资源文件**
   <img src="assets/multi/floder_1.png" alt="资源文件" width="400">

### 2. 迁移资源文件

如果游戏安装得较早，或者手动迁移过资源目录，上一步中的资源目录大小应该非常小，这时候需要重新迁移：

1. 删除安装目录下的资源文件夹 `Unity`
   <img src="assets/multi/floder_2.png" alt="资源文件" width="600">
2. 打开启动器设置
   <img src="assets/multi/launcher_1.png" alt="启动器1" width="600">
3. 打开游戏资源管理
   <img src="assets/multi/launcher_2.png" alt="启动器2" width="600">
4. 点击选择该目录，然后点击迁移，等待迁移完成
   <img src="assets/multi/launcher_3.png" alt="启动器3" width="600">

### 3. 复制启动器

只需复制启动器相关文件夹即可实现多开，每个启动器之间账号独立存储，不会影响。

1. 复制下图中的 **`Launcher`、`NIKKE`、`sail_files` 三个文件夹** 到一个新的目录中，比如 `NIKKE2`
   <img src="assets/multi/floder_3.png" alt="复制启动器" width="600">
2. 打开 `Launcher` 目录，**将启动器 exe 重命名**，比如 `nikke_launcher2.exe`
   <img src="assets/multi/floder_4.png" alt="重命名启动器" width="600">
3. 打开新的启动器后，设置中的资源文件夹路径还是原始安装路径即为成功

### 4. NKAS 脚本配置

游戏多开后，需要为第二个游戏实例在 NKAS 的 Web UI 中新建一个配置文件（在配置管理页的「多开」中添加），并在该配置文件中按以下方式修改「PC客户端」设置：

1. 「启动器路径」指向重命名后的启动器 exe，例如 `E:\NIKKE2\Launcher\nikke_launcher2.exe`
2. 关闭「自动填充字段」，并手动填写「启动器进程」为 `nikke_launcher2.exe`（与重命名后的 exe 文件名一致）

> **注意**：NKAS 默认开启「自动填充字段」，此时脚本只会使用固定的启动器进程名（国际服 `nikke_launcher.exe`、港澳台服 `nikke_launcher_hmt.exe`）。重命名后的启动器进程名与之不匹配，会导致脚本报 `Launcher failed to start`，因此多开实例必须按上述方式手动配置。

### 同时运行的限制

> **重要**：默认的 `pyautogui`（前台模式）下，NKAS 控制 PC 客户端时需要把游戏窗口切到前台并接管鼠标，因此同一桌面上的两个游戏实例**无法同时跑脚本**，多开会互相抢占鼠标和前台窗口，只能错开时间运行。
>
> 将 `控制方案` 设置为 `postmessage`（后台模式）后，游戏窗口 **不会被前置**，但脚本仍会短暂移动真实光标，同一桌面上两个实例同时跑脚本仍会互相竞争光标，可能相互干扰。

如需两个实例无干扰地同时运行脚本，请参考远程多用户方案：[后台运行](https://github.com/megumiss/NIKKEAutoScript/wiki/Run-in-Background.zh-CN)
