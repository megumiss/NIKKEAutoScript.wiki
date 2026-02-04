## Using NKAS - PC Client

## Preparations Before Use
- Game launcher and game client language must be set to **Simplified Chinese**.
- When using NKAS to launch the client, the game's automatic HDR will be disabled (if the corresponding option is enabled). The system's HDR switch is not affected. If you **only** launch the game client **manually**, you **must disable HDR first**.
- The game client must be set to **Windowed Mode**, either horizontal or vertical.
- Must run NKAS with **Administrator Privileges**. It is recommended to check `Run this program as an administrator` in `Properties - Compatibility`.

> ⚠️ If your system account is the local `Administrator` account, you may not need to check `Run this program as an administrator`.  
> ⚠️ After NKAS starts, the game window will be brought to the foreground and **take control of the mouse**. **It cannot run in the background**.  
> ⚠️ If you want to run it in the background, please refer to: [March 7th's Remote Multi-User Guide](https://m7a.top/#/assets/docs/Background)  

### Resolution Requirements
- Screen resolution `width` must be greater than **720** pixels, and `height` must be greater than **1280** pixels.
- Users with `1080P (1920*1080)` screens need to enable **Screen Rotation** in the NKAS settings. When you click start, the screen will automatically be set to portrait mode.

> ⚠️ A remaining flaw: When stopping NKAS manually or via a hotkey, the screen cannot be restored automatically. You need to manually set the screen orientation in `Tools - Screen Rotation`.

### The following are alternative solutions
- Users with `1080P (1920*1080)` screens ~~cannot use it directly~~, and can try any of the following solutions:
  1.  In the `PC Client` settings, check `Rotate Screen`. When you click start, the screen will rotate to portrait mode to meet the vertical resolution requirement. After the task ends, it will automatically rotate back to landscape mode, or you can use the hotkey `Ctrl+F12` to manually rotate it back to landscape.
  2.  Use a **physical secondary monitor, graphics card spoofer (headless plug), or software-based virtual secondary screen** that meets the resolution requirements. Then, in the `PC Client` settings, check `Multi-monitor Mode` and select the `Game Window Target Screen`.
  3. Change the screen `Display orientation` to `Portrait`.
  4. Use `UU Remote` (install on both phone + PC), use your phone to remote control the PC, and change the resolution to `Follow this device`. After confirming `Whether to use Super Screen`, change the resolution again to **2K/4K**. At this point, you can use your phone to remotely start the script.
  5. Use `Windows Multi-User Remote`. For a detailed tutorial, please refer to: [March 7th's Remote Multi-User Guide](https://m7a.top/#/assets/docs/Background). This method can also achieve background operation.
  6. NVIDIA card users can try using the DSR option in the NVIDIA Control Panel to change the screen resolution to 2K or 4K. AMD card users can do the same; there is a similar option in the AMD driver settings (called VSR). Please search for specific tutorials.

### Recommended In-Game Settings

- Recommended in-game settings are as follows:

  <img src="assets/usage/game_setting5.png" alt="Game Setting 5" width="300">
  <img src="assets/usage/game_setting6.png" alt="Game Setting 6" width="300">
  <img src="assets/usage/game_setting7.png" alt="Game Setting 7" width="300">
  <img src="assets/usage/game_setting8.png" alt="Game Setting 8" width="300">

> ⚠️ **Important**: **Bloom Effect** and **Color Grading** must be turned on, otherwise the script will not run properly.
> If `Auto-click red circles` is enabled in the settings, **Sync Aim with Tap Position** must be turned on, and **Show Damage Numbers** is recommended to be turned off.

---

## Configuring NKAS

### Basic Settings
1. In `NKAS - NKAS Settings`, change `Client Platform` to `Windows (PC Client)`.
2. In `NKAS - PC Client`, configure the following options:
   - Select the `Game Client` you are using.
   - Fill in the `Launcher Path`. Window Title and Process fields can be left blank.
   - Game account and password must be **pasted** into the input box (manual typing is not supported). After filling them in, it will automatically log in if the session expires.

> ⚠️ Before switching game clients, you need to clear the Window Title and Process fields.
> Account and password will be encrypted and stored in `config/xxxx.acc`. Please keep it safe.
> If the script prompts `Incorrect game resolution` after starting, you need to enable `Resolution Compatibility Mode`.

### Task Configuration
1. Select the tasks you want to run in the sidebar.
2. Enable the tasks and configure their specific parameters.

   <img src="assets/usage/usage_3.png" alt="Task Configuration" width="600">

### Starting Tasks
1. Click the **Start** button at the top of the sidebar.
2. The task queue will display all enabled tasks.

   <img src="assets/usage/usage_4.png" alt="Task Queue" width="600">

---

## Other

### Hotkeys / API
#### Default Hotkeys

- **F8** Update, corresponds to API `POST 127.0.0.1:12271/api/update`
- **F9** Start, corresponds to API `POST 127.0.0.1:12271/api/{config_file_name}/start`
- **F10** Stop, corresponds to API `POST 127.0.0.1:12271/api/{config_file_name}/stop`
- **F11** Restart, corresponds to API `POST 127.0.0.1:12271/api/restart`
- **Ctrl+F12** Screen Rotation, corresponds to API `POST 127.0.0.1:12271/api/rotate`

> ⚠️ When using hotkeys, the corresponding action will be executed for instances in all configuration files.

#### Custom Hotkeys

Copy `config/shortcuts.template.yaml` and rename it to `config/shortcuts.yaml`. Modify `config/shortcuts.yaml` to customize hotkeys:
- UPDATE: F8, Update
- START: F9, Start
- STOP: F10, Stop
- RESTART: F11, Restart
- ROTATE: Ctrl+F10, Screen Rotation
- DEV_TOOLS: Ctrl+Shift+I, Developer Tools
- REFRESH: Ctrl+R, Refresh
- HARD_REFRESH: Ctrl+Shift+R, Hard Refresh

### 24-Hour Operation
1. NKAS supports 24-hour operation by default, but it requires the computer to be `on 24/7` and `never lock`.

### Running NKAS on a Schedule
1. Use a smart plug, wake-on-AC, or other methods to set the computer to start automatically.
2. Use [Turn on automatic logon in Windows](https://learn.microsoft.com/en-us/troubleshoot/windows-server/user-profiles-and-logon/turn-on-automatic-logon) to set up automatic login on boot.
3. Add a `Scheduled Task` to run NKAS automatically.
   - Open the system's `Task Scheduler`.
   - Click `Create Task` on the right side.
   - On the General tab, fill in a name, check `Run only when user is logged on` and `Run with highest privileges`.
     <img src="assets/usage/task_1.png" alt="Task Config" width="600">
   - On the Triggers tab, create a new trigger. You can set a suitable schedule and frequency according to your needs, recommended for after 8 AM daily.
   - Modify `config/deploy.yaml`, add the `Run` parameter under `Webui`. See the description in `deploy.template.yaml` for details.
   - On the Actions tab, create a new action. Select the action `Start a program`. For `Program/script`, select the path `deploy\launcher\nkas_auto.bat` under the script's extracted path.
     <img src="assets/usage/task_2.png" alt="Task Config 1" width="600">  
     **The following content is deprecated**  
     ~~If you need to start only the instance for a specific configuration file, you need to add two arguments, the first is the port, and the second is the configuration file name:~~
     <img src="assets/usage/task_3.png" alt="Task Config 2" width="600">
   - Click OK.