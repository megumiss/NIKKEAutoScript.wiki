## Interactive Control

> Control the game right from the screen preview card on the overview page: click the **Control** button and the JPEG polling preview is replaced by a live ws-scrcpy video stream. You can click, drag and swipe the game in your browser, with a control bar on the right (power, volume, navigation keys, screenshot, fullscreen, keyboard, etc.).

## 1. Requirements & Limitations

All of the following must be satisfied, otherwise the control button stays disabled (hover it to see the reason):

| Limitation | Description |
| --- | --- |
| Emulator instances only | Client platform must be **ADB (emulator)**; Windows PC client instances are not supported |
| Serial must not be auto | ws-scrcpy connects to a device by a fixed serial, so **Emulator Serial** must be set explicitly (e.g. `127.0.0.1:16384`, `192.168.x.x:5555`) |
| Self-hosted ws-scrcpy | NKAS does not bundle the service; see the deployment section below |
| Network | The machine running the NKAS backend must be able to reach the ws-scrcpy URL (the page and static assets are proxied through the backend); **the browser must also be able to reach it directly** (the video WebSocket connects straight from the browser — a reverse proxy must support WebSocket upgrades) |

Additional notes:

- While interactive mode is active, JPEG polling of the preview is paused and resumes after you exit.
- Bitrate / frame rate settings only apply **when the connection is established**; after changing them, exit and re-enter control mode.
- Quality settings saved manually in the ⋮ menu of the stream page take precedence over the initial values pushed by NKAS.
- Manually operating the game while the script is running may confuse the script's image recognition — use with care.

## 2. Deploying ws-scrcpy

NKAS targets the [n1n3b1t/ws-scrcpy](https://github.com/n1n3b1t/ws-scrcpy) fork. You can deploy it directly with the Docker image [megumiss/ws-scrcpy](https://hub.docker.com/repository/docker/megumiss/ws-scrcpy/general).

### docker-compose template

```yaml
version: '3.8'

services:
  ws-scrcpy:
    image: megumiss/ws-scrcpy:latest
    container_name: ws-scrcpy
    restart: unless-stopped

    ports:
      - "8000:8000"

    volumes:
      - ./config.yaml:/app/config.yaml:ro
      - /dev/bus/usb:/dev/bus/usb
      - /run/udev:/run/udev:ro
      - ./adb-keys:/root/.android

    device_cgroup_rules:
      - 'c 189:* rwm'

    environment:
      - NODE_ENV=production

    # In-container adb reconnect loop: edit the addresses to match your
    # emulators/redroid instances
    command: >
      sh -c "
      adb start-server;
      (
        while true; do
          adb connect 192.168.31.216:5555 > /dev/null 2>&1;
          adb connect 192.168.31.217:5555 > /dev/null 2>&1;
          adb connect 192.168.31.218:5555 > /dev/null 2>&1;
          adb connect 192.168.31.219:5555 > /dev/null 2>&1;
          adb connect 192.168.31.220:5555 > /dev/null 2>&1;
          sleep 60;
        done
      ) &
      npm start
      "
```

Template notes:

- **Network**: `ports` maps the container's port 8000 to the host, so the service is reachable at `http://<host-ip>:8000`. For cross-subnet or other special needs you can switch to macvlan or other network modes — see the Docker docs.
- **USB mounts** (`/dev/bus/usb`, `/run/udev`, `device_cgroup_rules`) are only needed for USB-attached devices; for network adb (redroid, emulators) you can remove them.
- **adb-keys**: mounting the adb key directory avoids repeated authorization prompts; the first connection still needs to be approved on the device (check "always allow").
- **Auto reconnect**: the loop in `command` runs `adb connect` for each listed device every 60 seconds so devices that reboot are picked up again — adjust the addresses to your setup.
- **config.yaml**: ws-scrcpy's own configuration (port, auth, etc.); see the project repository. Remove the mount if unused.

### Verify the deployment

Open `http://<host-ip>:8000` in a browser — seeing the device list means it works. The device must appear there (i.e. visible to `adb devices` inside the container) or NKAS cannot connect to it.

> 💡 You can also put ws-scrcpy behind a reverse proxy such as Nginx (optionally with Basic auth) and fill the proxy URL into NKAS, but the proxy must support WebSocket upgrades.

## 3. Configuring NKAS

Go to **Instances** → your instance → the **NKAS** (⚙️) group → **Emulator**, and find the **Interactive Control** group at the bottom of the page:

| Setting | Description |
| --- | --- |
| ws-scrcpy URL | The ws-scrcpy service address, e.g. `http://192.168.1.100:8000` or a reverse-proxy URL like `https://scrcpy.example.com:4433`. Leave empty to disable interactive mode |
| Video bitrate | Initial video bitrate (bps), default `16000000`. Higher means sharper image and more bandwidth; keep the default on LANs |
| Video frame rate | Initial frame rate cap, default `60` |

> 💡 The initial resolution cap is fixed at 1280; other quality parameters can be tuned in the ⋮ menu at the top right of the stream view.

## 4. Usage

1. Open the instance's **Task overview** page and expand the **Screen preview** card on the right.
2. Click the **pointer icon** (Control) in the card header to enter interactive mode; the picture switches to a live video stream.
3. Operate the game with mouse clicks and drags; use the **sidebar icon** to collapse/expand the control bar on the right.
4. Click the pointer icon again to exit interactive mode and return to the normal preview.
