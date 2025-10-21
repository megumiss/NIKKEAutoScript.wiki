## Running in the Background

NKAS supports both PC client and emulators (Android). Although emulators naturally support background operation, Shift Up (SU) prohibits emulator login, so **other Android devices** must be used to bypass emulator detection for background use.
The PC client, due to limitations in the NKAS PC adaptation code, can only be used in the foreground, but **remote local multi-user desktop** can be used to achieve background operation.

### Android Device

#### Device Requirements
- ARM development board, 3588/3568 cores recommended, 8GB of RAM or more, and requires an adapted system that can properly call the GPU. The price is around 500-1000 CNY.
  It's best to also have knowledge of Linux and Docker, as they will be used for installation and troubleshooting.
  This solution has been verified and works properly. Moreover, the redroid container used supports multi-instance, allowing you to run scripts for Azur Lane and Arknights at the same time.
  However, NKAS has not yet been deployed on an ARM device using Docker. It is theoretically supported but has not been tested (my NKAS and game are deployed separately).

- Mac with M-series chip, installing MuMu emulator (ARM version) on the Mac, can also bypass detection.
  But the same problem exists: NKAS has not been directly deployed on an ARM device. It is theoretically possible to use Docker directly, but it has not been tested.

#### 3588 Development Board

To be written later

#### M-series Chip Mac

I don't have this device, please research it yourself.

### PC Client

References:
- [NKAS PC Client Background Usage](https://www.bilibili.com/video/BV1wcHszLE6S)
- [March 7th's Remote Multi-User Guide](https://m7a.top/#/assets/docs/Background) Re-translation