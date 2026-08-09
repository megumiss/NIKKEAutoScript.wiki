# NIKKEAutoScript (NKAS) Update Guide

> **Need Help**  
> If you encounter problems during the update, you can get help through the following methods:
> - Submit an issue at [GitHub Issues](https://github.com/megumiss/NIKKEAutoScript/issues)
> - Join the QQ support group: [823265807](https://qm.qq.com/q/ibQKuQI9Ko)

---

## What You Need to Do Daily

**Usually nothing.** With the default configuration, NKAS automatically completes Source updates at startup and while running:

- Automatically pulls the latest source code and installs dependencies at every startup (see "Update at Startup")
- Checks for new versions on a schedule in the background while running, and automatically restarts to complete the update at a specified time in the early morning each day (see "Automatic Update While Running")

Manual intervention is only needed in the following cases: you want to update to the latest version immediately, an update fails and needs troubleshooting, or you have disabled automatic updates yourself.

---

## Two Update Channels

NKAS has **two independent update channels**; please note the difference:

| Channel | Update Target | Update Method |
|------|----------|----------|
| **Source update** | The script itself (Python code, template images, UI texts, etc.) | git pull to the latest commit + pip install dependencies |
| **Launcher update (desktop update)** | The `nkas.exe` desktop shell program itself | Download, verify, replace `nkas.exe`, and restart automatically |

The versions of the two channels do not affect each other: **the desktop version number is independent of the project's Release version number**. A new script source does not mean a new launcher, and vice versa.

---

## How Automatic Updates Work

### Update at Startup

Every time NKAS starts, the launcher first performs a Source update:

1. When `AutoUpdate: true`, it automatically executes `git pull`, updating the source to the latest commit of the selected branch
2. When `InstallDependencies: true`, it automatically installs/completes Python dependencies

> 💡 **Update Failure Does Not Block Startup**  
> If the startup update fails (e.g., network unreachable), NKAS skips the update and continues to start, and pops up an "Auto update failed" notification in the Web UI; a notification is also shown on success, displaying the version updated to and the number of commits it includes.

### Automatic Update While Running

While NKAS is running, the built-in updater works in the background:

1. Every "check update interval" (`CheckUpdateInterval`, default 5 minutes), it runs `git fetch` and compares commits; when a new version is found, the Web UI prompts "New version found, you can update on the Update page"
2. Every day at the "daily auto-restart time" (`AutoRestartTime`, default 03:50), if an update is detected, NKAS waits for running instances to finish before automatically performing the update and restarting; **after the restart, instances that were running before the restart are automatically resumed**; if the instance still hasn't ended after more than 10 minutes of waiting, it will be force-stopped and then updated

> ⚠️ **Note**  
> Scheduled restart updates rely on `EnableReload: true` (default). If you change `EnableReload` to `false`, the scheduled check will still find new versions, but NKAS will not automatically restart to update at `AutoRestartTime`; you will need to update manually on the "Update" page.

---

## Manual Update

### Web UI Update Page

Click "⚙️ Update" in the left sidebar of the Web UI to enter the Update page, which is divided into two sections, "Source update" and "Launcher update", plus an "Update history" list.

The "Source update" section displays the current version (commit hash) and provides the following actions:

- **Check for updates**: Immediately check whether a new version is available
- **Update now**: Appears when a new version is detected. After clicking, it waits for running instances to finish before performing the update; after the update completes, it automatically restarts and refreshes the page; the update can be cancelled at any time, and the paused instances will be resumed after cancellation
- **Retry update**: Appears after the last update failed; click to re-run the update
- **Force restart**: Restarts the NKAS backend directly without updating (this interrupts running tasks; confirmation required)

The "Update history" list shows the most recent commits and marks the current version.

### updater.bat

Double-click `updater.bat` in the project root directory (its content is `start .\toolkit\python.exe .\deploy\installer.py`); it re-pulls the project and installs the environment, and is the official repair entry when installation fails / the environment is corrupted.

---

## Desktop (Launcher) Update

The desktop update **only targets the `nkas.exe` desktop shell itself** (the 1.x Tauri desktop client) and is completely independent of the Source update:

- When accessing the Web UI via a browser, the "Launcher update" section is unavailable (button disabled, with the prompt "This feature is only available in 1.x versions")
- The desktop client **automatically checks for updates once at startup** in the background; when a new version is found, a notification pops up. You can manually check on the "Launcher update" section of the "Update" page or click "Update now"
- The update will **interrupt running tasks and automatically restart the program**; confirm before clicking update
- After the update package is downloaded, its file size and SHA-256 are verified; if the replacement fails, it automatically rolls back to the old version; update logs are recorded in files named with a date prefix `*_desktop.txt` under the `log/` directory

The update source is controlled by the "Desktop update manifest URL" (`DesktopUpdateManifest`) configuration item:

| Value | Description |
|------|------|
| `https://nkas.megumiss.top/releases/latest/nkas-desktop.json` (default) | Official server, faster for users in Mainland China |
| `https://github.com/megumiss/NIKKEAutoScript/releases/latest/download/nkas-desktop.json` | Update from GitHub Release |

---

## Update-related Configuration (Reference)

All update-related configuration is located in the `config/deploy.yaml` file. You can edit the file directly, or modify it online on the "**Deploy**" page of the Web UI. In general, no changes are needed; the following is for reference when you need to customize.

> ⚠️ **Note**  
> Modifying deployment configuration may cause update failures or the program failing to start. **Changes take effect after a restart**; please be careful. The Deploy page provides a "Restore defaults" feature, which restores with one click based on templates (International / Mainland / Docker International / Docker Mainland).

### Git Section (Update Source)

| Config Item | Default | Description |
|--------|--------|------|
| `Repository` | See notes below table | NKAS repository URL |
| `Branch` | `master` | Update branch |
| `GitExecutable` | `./toolkit/Git/mingw64/bin/git.exe` | git executable path; users of the one-click installation package can just use the default built-in git |
| `GitProxy` | `null` | git proxy |
| `SSLVerify` | `true` | SSL certificate verification |
| `AutoUpdate` | `true` | Automatically update NKAS at startup (see "Update at Startup") |

- Optional `Repository` values: users in Mainland China prefer `https://git.megumiss.top/megumiss/NIKKEAutoScript` (default of the Mainland template), which is faster and more stable to download; the Gitee source `https://gitee.com/megumiss/NIKKEAutoScript` is a backup option (may require login); international users use the GitHub source `https://github.com/megumiss/NIKKEAutoScript` (default of the International template)
- `Branch`: regular users should use the stable `master` branch; developers can switch to `dev` and other branches to try new features
- `GitProxy`: users in Mainland China can fill in a local http proxy (`http://127.0.0.1:{port}`) or socks5 proxy (`socks5://127.0.0.1:{port}`)
- `SSLVerify`: can be set to `false` in untrusted network environments

### Python Section (Dependency Installation)

| Config Item | Default | Description |
|--------|--------|------|
| `PypiMirror` | See notes below table | PyPI mirror source, affects the download speed of dependency packages |
| `InstallDependencies` | `true` | Automatically installs/completes Python dependencies at startup |
| `RequirementsFile` | `requirements.txt` | Dependency list file path; **Docker deployments use `./deploy/docker/requirements.txt`** |

- Default `PypiMirror`: Aliyun source `https://mirrors.aliyun.com/pypi/simple` for the Mainland template, and `null` (using the official PyPI source) for the International template

### Update Section (Automatic Update Behavior)

| Config Item | Default | Description |
|--------|--------|------|
| `EnableReload` | `true` | Enables automatic updates and the built-in updater (hot reload) feature |
| `CheckUpdateInterval` | `5` | Update check interval (minutes); `0` disables scheduled checks |
| `AutoRestartTime` | `03:50` | Daily auto-restart time; `null` disables it |
| `DesktopUpdateManifest` | `https://nkas.megumiss.top/releases/latest/nkas-desktop.json` | Desktop update manifest URL (see "Desktop (Launcher) Update") |

- After changing `EnableReload` to `false`, automatic restart updates will no longer execute
- `AutoRestartTime`: if an update is detected at this time, NKAS automatically restarts to complete the update and resumes the instances that were running before the restart

---

## Update Failure Troubleshooting

The vast majority of update failures are network problems; troubleshoot in the following order:

1. **Change the update source**: set `Repository` to `https://git.megumiss.top/megumiss/NIKKEAutoScript` (preferred in Mainland China) or `https://github.com/megumiss/NIKKEAutoScript` (international); you can also modify it on the "Deploy" page
2. **Configure a proxy**: fill in a local proxy address in `GitProxy` (`http://127.0.0.1:{port}` or `socks5://127.0.0.1:{port}`)
3. **Check dependency installation**: if dependency packages fail to download, change `PypiMirror` to a domestic mirror (e.g., Aliyun `https://mirrors.aliyun.com/pypi/simple`)
4. **Repair with updater.bat**: double-click `updater.bat` in the project root directory (see "Manual Update")

> 💡 For solutions to more update-related errors (such as `reject by gitee`, Git Credential Manager popup, etc.), please refer to [Troubleshooting](https://github.com/megumiss/NIKKEAutoScript/wiki/Error-Handling).

---

## Updating a Docker Deployment

Under a Docker deployment (`deploy/docker/`), NKAS updates are divided into two levels:

### Source Update Inside the Container (Same as Windows)

`docker-compose.yml` mounts the project directory into the container (`.:/app/NIKKEAutoScript:rw`), and the built-in updater also runs inside the container. Therefore:

- Keeping the `AutoUpdate` / `CheckUpdateInterval` / `AutoRestartTime` configurations lets NKAS inside the container automatically update the source, and the update directly applies to the project directory on the host machine
- You can also manually update on the "Update" page of the Web UI, exactly the same as on Windows
- Docker deployments should use the Docker-specific templates (`config/deploy.template-docker.yaml` / `deploy.template-docker-cn.yaml`, restorable with one click on the "Deploy" page); main differences from the Windows template:
  - `GitExecutable`: `/usr/bin/git`
  - `PythonExecutable`: `/usr/local/bin/python`
  - `RequirementsFile`: `./deploy/docker/requirements.txt`

### Image (Base Environment) Update

The container image provides the base environment such as Python and system dependencies; the image does not contain the NKAS source (the source comes from the mounted directory). When the base environment needs updating, rebuild or pull the image (the image in `docker-compose.yml` is `megumiss/nkas:latest`, and the build context is `deploy/docker/`) and recreate the container.
