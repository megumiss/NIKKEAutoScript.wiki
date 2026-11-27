# NKAS Quick Installation Guide (Windows PC client)

Follow these steps to install NKAS and run it for the first time with the NIKKE PC client on Windows.

## 1. Download and launch NKAS \*

1. Open [GitHub Releases](https://github.com/megumiss/NIKKEAutoScript/releases). Under **Assets** in the latest release, download `NKAS_xxx_full-cn.7z`.
2. Use 7-Zip or a similar tool to extract the entire archive to a path with only ASCII characters, such as `D:\NKAS`. Allow about 2 GB of free space; use a drive other than C: if possible.
3. Right-click `nkas.exe` in the extracted folder and select **Run as administrator**.

## 2. Install a virtual mouse driver \*

Use either the driver bundled with NKAS or the one included with Logitech G HUB. You only need one.

- **Without G HUB:** In the NKAS desktop app, open **Tools → Virtual mouse driver**, click **Install driver**, and approve the Windows prompt. Wait until the status in the upper right reads **Installed**. Restart Windows if prompted.
- **With G HUB:** Open **Tools → Virtual mouse driver** and check that the status is **Installed**. If NKAS does not detect an existing G HUB installation, you may need to uninstall G HUB, restart Windows, and reinstall it.

<img src="assets/quick/virtual_mouse_driver.png" alt="Virtual mouse driver installation and status" width="800">

Select your instance in the sidebar, then open **NKAS → PC Client → PC Client Settings**. Set **Mouse Control Scheme** to `driver` (driver-level foreground mode). For **Mouse Move Method**, `cursor` (direct positioning) is recommended. See [PC Client Guide → Control Scheme](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client#control-scheme) for details.

<img src="assets/quick/mouse_control.png" alt="Mouse control scheme and movement settings" width="700">

## 3. Set up a virtual display

This step is intended for a single 1920×1080 display. Skip it if your display already meets the resolution requirements.

1. Install the [ParsecVDD driver](https://github.com/nomi-san/parsec-vdd/releases/download/v0.45.1/ParsecVDisplay-v0.45-setup.exe).
2. Right-click **ParsecDisplay** in the Windows notification area, turn off **Options → Run on startup**, then select **Exit**.
3. For your instance, open **NKAS → PC Client → Virtual Display**. Turn on **Enable VDD Virtual Display**, select `ParsecVDD` as the **Virtual Display Type**, and turn on **Auto-Manage VDD Screen**.

<img src="assets/quick/vdd.png" alt="ParsecVDD and automatic display management settings" width="700">

## 4. Select the game paths \*

Under **NKAS → PC Client → PC Client Settings**, set **Game Client** to the version you use (Global or Hong Kong/Macao/Taiwan). Open **Select game client** and choose the detected installation. If none is listed, select the launcher path and the game path manually.

<img src="assets/quick/game_path.png" alt="Game client, launcher path, and game path settings" width="700">

## 5. Configure the game \*

1. Set both the launcher language and the in-game language to **Simplified Chinese**. The labels below match the Chinese game UI.
2. Open **设置 → 画质** (Settings → Graphics) and apply these settings:

   | Option | Required value |
   | --- | --- |
   | 画面模式 (Display mode) | 视窗模式 (Windowed) |
   | 光晕效果 (Bloom) | ON |
   | 颜色分级 (Color grading) | ON |

3. Under **设置 → 战斗** (Settings → Battle), we recommend turning off automatic Nikke switching, focus on new targets, screen shake, damage numbers, and the aim guide to reduce visual changes during automation.
4. If **Auto-click red circles during battle** is enabled in NKAS, you must also turn on **同步游标与准星** (sync the cursor and crosshair) under **设置 → 战斗 → 操作**.

## 6. Enable tasks and start the instance \*

1. Select your instance in the sidebar. Open each task you want to run, enable it, and adjust its settings as needed.
2. Open **Overview** and click **Start** on the instance card.

For more options, see the [Configuration Guide](https://github.com/megumiss/NIKKEAutoScript/wiki/Configuration-Guide) and the [PC Client Guide](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client). If installation or startup fails, see [Troubleshooting](https://github.com/megumiss/NIKKEAutoScript/wiki/Error-Handling) and the [FAQ](https://github.com/megumiss/NIKKEAutoScript/wiki/Frequently-Asked-Questions).
