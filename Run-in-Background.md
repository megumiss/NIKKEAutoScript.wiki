## Running in the Background

NKAS supports both PC client and emulators (Android). Although emulators naturally support background operation, Shift Up (SU) prohibits emulator login, so **other Android devices** must be used to bypass emulator detection for background use.

For the PC client, NKAS now supports background operation: see [Control Scheme](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client#control-scheme).
However, the script's mouse and keyboard input still depends on a real interactive desktop session; it cannot work when the screen is locked or in sessions without a login. If you need locked-screen AFK or a fully isolated session, use the **remote local multi-user desktop** approach (see the [PC Client](#pc-client) section below).

Choose a solution based on your client type:

**PC Client**
- Want the game window occluded and no foreground stealing → set the `Mouse Control Scheme` to `postmessage` (background mode), see [Control Scheme](https://github.com/megumiss/NIKKEAutoScript/wiki/Usage-Guide-PC-Client#control-scheme)
- Need locked-screen AFK or a fully isolated session → [PC Client (Remote Multi-User Desktop)](#pc-client)

**Mac**
- Use an M-series chip Mac → [M-series Chip Mac](#m-series-chip-mac)

**Android Device** (natively supports background operation, but requires a non-emulator Android environment to bypass SU detection)
- Have a spare ARM development board → [3588/3568 Development Board (redroid)](#35883568-development-board-redroid)
- Have no local Android device and are willing to pay → [Cloud Phone (Network ADB)](#cloud-phone-network-adb)

In addition, NKAS itself supports [Docker Deployment](#docker-deployment), suitable for 24/7 operation on a server/NAS (used together with Android device solutions).

### PC Client

**Target users**: Those who have only one Windows PC and want the script to run in the background while using the computer normally.

Core idea: Mouse input must happen in a real logged-in desktop session, so a remote multi-user desktop is used to create a separate user session for the script — the script runs in the foreground in that session, while the session you use normally is unaffected.

References:

- [NKAS PC Client Background Usage](https://www.bilibili.com/video/BV1wcHszLE6S)
- [March 7th's Remote Multi-User Guide](https://m7a.top/#/assets/docs/Background)

### M-series Chip Mac

**Target users**: Users whose primary device is an M-series chip Mac.

Known info: Installing the Mac ARM version of the MuMu emulator can bypass emulator detection; on the NKAS side, Docker deployment is theoretically possible (see the [Docker Deployment](#docker-deployment) section below).

> **To be supplemented/verified**: The author does not have this device, so there is no complete tutorial for this solution yet — you will need to research it yourself.

### Android Device

Android natively supports background operation, but SU prohibits emulator login, so a non-emulator Android environment is required to bypass detection. All of the following solutions connect NKAS to control an Android device via adb; choose based on your circumstances.

#### 3588/3568 Development Board (redroid)

**Target users**: Those with a spare ARM development board (or willing to buy one, priced around 500-1000 CNY) and some Linux and Docker knowledge (needed for installation and troubleshooting).

Device requirements: A development board with 3588/3568 cores is recommended, with 8GB RAM or more, and an adapted system that can properly call the GPU.

Run a [redroid](https://github.com/remote-android/redroid-doc) container via Docker on the development board to obtain a full Android system, then install and run the game inside the container; NKAS connects to the redroid container via adb to operate. redroid supports multiple containers, so you can run multiple games at the same time (e.g., Azur Lane and Arknights simultaneously).

This solution has been verified and works properly. NKAS can run on another x86 device, or be deployed on the same board as the game.

> **To be supplemented**: The specific setup steps (system flashing, GPU driver adaptation, redroid container parameters, etc.) are closely tied to the board and system image and have not been documented yet.

#### Cloud Phone (Network ADB)

**Target users**: Those with no local Android device who are willing to pay for a cloud phone service (e.g., Xingjielian).

NKAS cannot be deployed on the cloud phone itself, so NKAS must run on your local machine (or another device) and connect to the cloud phone via network adb.

Configuration: Cloud phone providers generally provide an adb connection address (in `IP:port` form); fill it directly into the emulator Serial config in NKAS. NKAS supports any `host:port` network adb serial.

> Note: Script speed is limited by network bandwidth and cloud phone performance; screenshot and operation latency will be noticeably higher than with local devices, so it is recommended to loosen task waiting times. This solution is theoretically supported but has not been tested yet.

### Docker Deployment

**Target users**: Those who want to run the script 24/7 on a server or NAS and have an Android device that can be connected via network adb.

NKAS officially supports Docker deployment; the repository provides:

- `docker-compose.yml`: Uses the `megumiss/nkas:latest` image (or a local build), host network mode, mounts the entire repository directory into the container
- `deploy/docker/Dockerfile`: The image build file
- `config/deploy.template-docker.yaml` and `config/deploy.template-docker-cn.yaml`: Deployment config templates for Docker environments (the latter uses domestic mirror sources)

There is no desktop environment inside the container, so Docker deployment is suitable for use with **Android devices (network adb)** and not for running the PC client.
