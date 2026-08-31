## Running Multiple Game Instances

> ⚠️ **Deprecated**: The multi-instance method described below (migrating the Unity resource directory, copying the `Launcher` / `NIKKE` / `sail_files` folders, and renaming the launcher executable) is **no longer valid** and does not apply to the current version. The content below is for reference only.
>
> **Current requirement**: The game directories must be **completely isolated** to run two game windows — each game instance needs a fully independent game installation directory (including its own complete `Launcher`, `NIKKE`, `sail_files` and resource files). You cannot share or reuse the same game directory / resource directory, otherwise the second game window cannot start properly.

This page describes how to run multiple NIKKE PC clients on the same computer: migrating the Unity resource directory, copying the launcher directory, renaming the launcher exe, and the corresponding NKAS script configuration after multi-instance.

Overall workflow:

1. Check the data directory status (migrate resource files first if necessary).
2. Copy the `Launcher`, `NIKKE`, and `sail_files` folders to a new directory.
3. Rename the launcher exe in the new directory.
4. Create a new configuration for the second instance in NKAS and modify the "PC Client" settings.

> **Note**: The original launcher exe names differ between clients. Global is `nikke_launcher.exe`, HK/TW is `nikke_launcher_hmt.exe`. The following uses Global's `nikke_launcher.exe` as an example; replace it with `nikke_launcher_hmt.exe` for HK/TW.

### 1. Check Data Directory Status

1. Open the game installation directory and check the size of the `Unity` folder. If the size is similar to the image below, you can proceed directly to **Copy the Launcher**; if it is noticeably small, read the next section **Migrate Resource Files** first.
   <img src="assets/multi/floder_1.png" alt="Resource Files" width="400">

### 2. Migrate Resource Files

If the game was installed a long time ago, or if you have manually migrated the resource directory, the resource directory size in the first step might be very small. In this case, you need to migrate it again.

1. Delete the resource folder `Unity` from the installation directory.
   <img src="assets/multi/floder_2.png" alt="Resource Files" width="600">
2. Open the launcher settings.
   <img src="assets/multi/launcher_1.png" alt="Launcher 1" width="600">
3. Open game resource management.
   <img src="assets/multi/launcher_2.png" alt="Launcher 2" width="600">
4. Click to select this directory, then click Migrate, and wait for the migration to complete.
   <img src="assets/multi/launcher_3.png" alt="Launcher 3" width="600">

### 3. Copy the Launcher

You only need to copy the launcher-related folders to run multiple instances. Each launcher stores its account information independently and will not affect others.

1. Copy the **`Launcher`, `NIKKE`, and `sail_files` folders** shown in the image below to a new directory, for example, `NIKKE2`.
   <img src="assets/multi/floder_3.png" alt="Copy Launcher" width="600">
2. Open the `Launcher` directory and **rename the launcher executable**, for example, `nikke_launcher2.exe`.
   <img src="assets/multi/floder_4.png" alt="Rename Launcher" width="600">
3. After opening the new launcher, if the resource folder path in the settings still points to the original installation path, it is successful.

### 4. NKAS Script Configuration

After multi-instancing the game, create a new configuration file for the second game instance in the NKAS Web UI (add it under "Multi-Instance" on the configuration management page), and modify the "PC Client" settings in that configuration file as follows:

1. Point the `Launcher Path` to the renamed launcher exe, e.g. `E:\NIKKE2\Launcher\nikke_launcher2.exe`.
2. Turn off `Auto-fill Fields`, and manually fill in the `Launcher Process` as `nikke_launcher2.exe` (matching the renamed exe file name).

> **Note**: NKAS enables `Auto-fill Fields` by default, in which case the script only uses the fixed launcher process name (Global `nikke_launcher.exe`, HK/TW `nikke_launcher_hmt.exe`). A renamed launcher process name does not match, causing the script to report `Launcher failed to start`. Therefore multi-instance configurations must be set up manually as above.

### Restrictions on Running Simultaneously

> **Important**: With the default `pyautogui` (foreground mode), NKAS brings the game window to the foreground and takes over the mouse, so two game instances on the same desktop **cannot run scripts at the same time** — they fight over the mouse and the foreground window, and can only run at staggered times.
>
> With the `Control Scheme` set to `postmessage` (background mode), the game window is **not** brought to the foreground, but the script still briefly moves the real cursor, so two instances on the same desktop running scripts simultaneously still compete for the cursor and may interfere with each other.

To run scripts on two instances simultaneously without interference, refer to the remote multi-user solution: [Run in Background](https://github.com/megumiss/NIKKEAutoScript/wiki/Run-in-Background)
