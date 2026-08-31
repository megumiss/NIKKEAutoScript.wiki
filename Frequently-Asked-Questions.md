## Frequently Asked Questions

If you have other usage problems, you can join the QQ group 823265807 for feedback.

**Index**

1. Server Restrictions
2. Can it run in the background?
3. Hotkeys
4. Running NKAS Automatically on Start
5. Running NKAS on a Schedule

### Usage

#### 1. Server Restrictions

Not supported.

Only the **Global** and **HK/TW** clients are supported.

#### 2. Can it run in the background?

Yes. The PC client now supports background mode; see [PC Client Guide - Control Scheme](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client#control-scheme).

For locked-screen AFK or a fully isolated session, see [Run in Background](https://github.com/megumiss/NIKKEAutoScript/wiki/Run-in-Background) (remote multi-user desktop, Docker, cloud phones, etc.).

#### 3. Hotkeys

| Hotkey | Function | Corresponding API |
| --- | --- | --- |
| **F8** | Update | `POST 127.0.0.1:12271/api/update` |
| **F9** | Start | `POST 127.0.0.1:12271/api/{config_file_name}/start` |
| **F10** | Stop | `POST 127.0.0.1:12271/api/{config_file_name}/stop` |
| **F11** | Restart | `POST 127.0.0.1:12271/api/restart` |
| **Ctrl+F12** | Screen Rotation | `POST 127.0.0.1:12271/api/rotate` |

> ⚠️ When using hotkeys, the corresponding action is executed for instances in all configuration files (they actually call `/api/all/start`, `/api/all/stop`).  
> ⚠️ Screen rotation (`/api/rotate`) only affects the **primary screen** and is a **landscape/portrait toggle** (landscape ↔ portrait), not a fixed rotation to a specific orientation. Multi-monitor users please note that secondary screens are not affected.

**Custom hotkeys**: Copy `config/shortcuts.template.yaml` and rename it to `config/shortcuts.yaml`, then modify `config/shortcuts.yaml` to customize hotkeys:
- UPDATE: F8, Update
- START: F9, Start
- STOP: F10, Stop
- RESTART: F11, Restart
- ROTATE: Ctrl+F12, Screen Rotation
- DEV_TOOLS: Ctrl+Shift+I, Developer Tools
- REFRESH: Ctrl+R, Refresh
- HARD_REFRESH: Ctrl+Shift+R, Hard Refresh

#### 4. Running NKAS Automatically on Start

Open the `Deploy` page under the `System` group in the sidebar, find the `Run` parameter under `Webui` and modify it (a restart is required to take effect).

#### 5. Running NKAS on a Schedule

1. Use a smart plug, wake-on-AC, or other methods to set the computer to start automatically.
2. Use [Turn on automatic logon in Windows](https://learn.microsoft.com/en-us/troubleshoot/windows-server/user-profiles-and-logon/turn-on-automatic-logon) to set up automatic login on boot.
3. Add a `Scheduled Task` to run NKAS automatically.
   - Open the system's `Task Scheduler`.
   - Click `Create Task` on the right side.
   - On the General tab, fill in a name, check `Run only when user is logged on` and `Run with highest privileges`.
     <img src="assets/usage/task_1.png" alt="Task Config" width="600">
   - On the Triggers tab, create a new trigger. Set a suitable schedule and frequency according to your needs; after 8 AM daily is recommended.
   - Modify the `Run` parameter: open the `Deploy` page under the `System` group in the sidebar, find the `Run` parameter under `Webui` and modify it in the UI (a restart is required to take effect).
   - On the Actions tab, create a new action. Select `Start a program`. For `Program/script`, select `deploy\launcher\nkas_auto.bat` under the script's extracted path.
     <img src="assets/usage/task_2.png" alt="Task Config 1" width="600">  
     **The following content is deprecated**  
     ~~If you need to start only the instance for a specific configuration file, you need to add two arguments: the first is the port, and the second is the configuration file name.~~
     <img src="assets/usage/task_3.png" alt="Task Config 2" width="600">
   - Click OK.
