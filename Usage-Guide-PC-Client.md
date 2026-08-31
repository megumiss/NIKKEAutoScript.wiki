## Using NKAS - PC Client

## 1. Prerequisites

### Runtime Environment
- Game launcher and game client language must be set to **Simplified Chinese**.
- The game client must be set to **Windowed Mode**, either horizontal or vertical.
- NKAS must be run with **Administrator Privileges**. NKAS checks privileges when you click Start; a popup will warn you if privileges are insufficient.
- When NKAS launches the client, the game's automatic HDR will be disabled (if the corresponding option is enabled). The system HDR switch is not affected. It is recommended to close the game client on the first launch.

### Resolution Requirements
- Screen resolution `width` must be at least **720** pixels, and `height` must be at least **1280** pixels.

**Users with `1080P (1920*1080)` screens must use one of the following solutions**:
1. Use a `VDD virtual display` (recommended): install the [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver/releases) (installing `Virtual.Display.Driver-vxx.xx.xx-setup-x64.exe` directly is recommended) to create a virtual display in the system.
   1. After installing the driver, open the system display settings, select the newly appeared screen, and set its resolution to 1920x1080 in portrait orientation.
   2. In the `PC Client` settings, check `Multi-monitor Mode`, click `Enable Virtual Display`, then select the virtual display in `Game Window Target Screen`.
   3. Check `Target Screen Is VDD Virtual Display` and `Auto-Manage VDD Screen`. The virtual display is automatically enabled when a task starts and disabled after it finishes, leaving your main screen completely unaffected.
2. Check `Rotate Screen` in the `PC Client` settings. When you click start, the screen will rotate to portrait mode to meet the vertical resolution requirement. After the task ends or NKAS is stopped manually, it will automatically rotate back to landscape mode, or you can use the hotkey `Ctrl+F12` to manually rotate it back to landscape.
3. Use a **physical secondary monitor, graphics card spoofer (headless plug), or software-based virtual secondary screen** that meets the resolution requirements. Then, in the `PC Client` settings, check `Multi-monitor Mode` and select the `Game Window Target Screen`.
4. Change the screen `Display orientation` to `Portrait`.
5. Use `UU Remote` (install on both phone + PC), use your phone to remote control the PC, and change the resolution to `Follow this device`. After confirming `Whether to use Super Screen`, change the resolution again to **2K/4K**. At this point, you can use your phone to remotely start the script.
6. Use `Windows Multi-User Remote`. For a detailed tutorial, please refer to: [March 7th's Remote Multi-User Guide](https://m7a.top/#/assets/docs/Background). This method can also achieve background operation.
7. NVIDIA card users can try the DSR option in the NVIDIA Control Panel to change the screen resolution to 2K or 4K. AMD card users can do the same; there is a similar option in the AMD driver settings (called VSR). Please search for specific tutorials.

### In-Game Settings

Recommended in-game settings are as follows:

<img src="assets/usage/game_setting5.png" alt="Game Setting 5" width="300">
<img src="assets/usage/game_setting6.png" alt="Game Setting 6" width="300">
<img src="assets/usage/game_setting7.png" alt="Game Setting 7" width="300">
<img src="assets/usage/game_setting8.png" alt="Game Setting 8" width="300">

> ⚠️ **Important**: **Bloom Effect** and **Color Grading** must be turned on, otherwise the script will not run properly.  
> If `Auto-click red circles` is enabled in the NKAS settings, **Sync Aim with Tap Position** must be turned on, and **Show Damage Numbers** is recommended to be turned off.

---

## 2. Configuring NKAS

Configure in the following order:

1. **Client Platform**: In the `NKAS Settings` page of the instance, change `Client Platform` to `Windows (PC Client)`.
2. **Launcher Path & Game Client**: On the `PC Client` page, select the `Game Client` you are using (Global / HK-TW), and select the `Launcher Path`. The title/process fields can be left to auto-fill with `Auto-fill Fields` enabled. The `Game Path` is usually filled in automatically based on the launcher path; change it manually if it is filled incorrectly.
3. **Multi-monitor Setup** (optional): To run the game window on a secondary / virtual screen, enable `Multi-monitor Mode` on the `PC Client` page and select the `Game Window Target Screen`.
   - The `Game Window Target Screen` dropdown lists the detected screens with their `Index | Resolution@Scale | Refresh Rate | Orientation` (e.g. `1 | 2560x1440 @100% | 144Hz | Landscape`). Select a screen that **meets the resolution requirements** (width ≥ 720, height ≥ 1280). Screen index order may differ from the order in the system display settings; distinguish by resolution / orientation.
   - After selection, the game window will be moved to the target screen on startup. Combine with `Game Window Position` to control the window position on the screen (Center / Left / Right / Top Left / Top Right).
   - Multi-monitor mode only decides which screen the game window is displayed on. `Ctrl+F12` screen rotation only affects the **primary screen**; secondary screens are not affected.
   - When using a VDD (Virtual Display Driver) virtual display: check `Target Screen Is VDD Virtual Display`, and select the `Game Window Target Screen` while the virtual display is enabled; with `Auto-Manage VDD Screen` checked, the virtual display is automatically enabled when a task starts and disabled after it finishes. You can also enable/disable it manually with the `Enable Virtual Display` / `Disable Virtual Display` buttons (requires Virtual Display Driver installed and NKAS run as administrator).
   - Typical use: when the primary screen resolution does not meet the requirements (e.g. a 1080P primary screen), use a physical secondary monitor / graphics card spoofer / software virtual secondary screen to host the game window, see solution 3 under "Resolution Requirements" above.
   - For laptop users with an external monitor, it is recommended to set the system screen to `Duplicate/Extend` instead of `Show only on x`.
4. **Account Settings**: In the `Account Settings` group on the `NKAS Settings` page, fill in the game `Account` and `Password` (only LiPass accounts are supported). After filling them in, it will automatically log in if the session expires.

> ⚠️ Before switching game clients, you need to clear the Window Title and Process fields.  
> Account and password will be encrypted and stored in `config/xxxx.acc`. Please keep it safe.

### Screenshot Method

The `Screenshot Method` option on the `PC Client` page decides how the script captures the game screen. Comparison of the three methods:

| Screenshot Method | Speed | Affected by Window Occlusion | Notes |
| --- | --- | --- | --- |
| `pyautogui` | Slower | Yes | Highest compatibility, most stable |
| `mss` | Fastest | Yes | Fastest speed |
| `PrintWindow` | Slightly slower than mss | **No** | Compatibility may be slightly worse |

> 💡 If the game window is frequently occluded by other windows, switch to `PrintWindow` — it is **not affected by occlusion** and can still capture the screen even when the game window is covered.

### Control Scheme

The `Control Scheme` option on the `PC Client` page (right below `Screenshot Interval`) decides how the script sends input to the game window:

| Scheme | Description |
| --- | --- |
| `pyautogui` (foreground mode) | Simulates physical mouse input; clicks, scrolling and swipes occupy the real mouse |
| `postmessage` (background mode) | Clicks, scrolling and swipes are sent as window messages (PostMessage) with brief real-cursor movement; the game window is **not** brought to the foreground and no foreground is stolen |

Notes for `postmessage` (background mode):

- The game window no longer needs to stay in the foreground: the script does not call `SetForegroundWindow` on the game window. **Select `PrintWindow` as the `Screenshot Method`** so the capture is not occluded by other windows.
- The launcher still depends on foreground input: background mode only applies to the game window (`Game`); login and other launcher steps still activate the window.
- The real mouse cursor briefly moves during operations — this is expected.

### Other Common PC Client Options

| Option | Description |
| --- | --- |
| `Screenshot Interval` | Interval between two screenshots; keeping the default is usually fine |
| `Game Window Position` | Move the game window to a specified position after launch (Center/Left/Right/Top Left/Top Right) to prevent the window from being occluded or going off-screen |
| `Disable Sound` | Automatically mute the game process while the script runs, and restore it after it stops; if not restored, enable it manually in the system volume mixer |

---

## 3. Starting the Script

### Task Configuration
1. In the `Instances` group in the sidebar, select the instance you want to configure and go to the task page you want to run.
2. Enable the task and configure its specific parameters.

> Note: The task configuration screenshots of the old interface (pywebio) no longer apply to the current interface. The current Web UI is the new interface; item locations match the descriptions in this document.

### Starting Tasks
1. Click **Start** on the instance card in the `Overview` page in the sidebar; or go to the instance's `Task Overview` page and click **Start** in the `Scheduler` card.
2. The `Task Overview` page shows the task queue, divided into `Running` / `Queued` / `Waiting` groups, with live logs on the right.

> ⚠️ The sidebar only has `Overview` / `Instances` / `System` navigation; the old `Start` button at the top of the old sidebar has been removed.
