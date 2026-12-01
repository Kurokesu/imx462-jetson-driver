# IMX462 kernel driver for NVIDIA Jetson

[![Code style](https://github.com/Kurokesu/imx462-jetson-driver/actions/workflows/code-style.yml/badge.svg)](https://github.com/Kurokesu/imx462-jetson-driver/actions/workflows/code-style.yml)
[![Version](https://img.shields.io/github/v/tag/Kurokesu/imx462-jetson-driver?sort=semver&filter=v*)](https://github.com/Kurokesu/imx462-jetson-driver/tags)
![JetPack 6.2.1](https://img.shields.io/badge/JetPack_6.2.1-L4T_36.4.4-brightgreen?logo=nvidia&logoColor=white)
![JetPack 6.2.2](https://img.shields.io/badge/JetPack_6.2.2-L4T_36.5.0-brightgreen?logo=nvidia&logoColor=white)
![JetPack 6.2.3](https://img.shields.io/badge/JetPack_6.2.3-L4T_36.5.2-brightgreen?logo=nvidia&logoColor=white)
![JetPack 7.2](https://img.shields.io/badge/JetPack_7.2-L4T_39.2.0-brightgreen?logo=nvidia&logoColor=white)
![JetPack 7.2.1](https://img.shields.io/badge/JetPack_7.2.1-L4T_39.2.1-brightgreen?logo=nvidia&logoColor=white)
![JetPack 7.2.2](https://img.shields.io/badge/JetPack_7.2.2-L4T_39.2.2-brightgreen?logo=nvidia&logoColor=white)

NVIDIA Jetson Orin kernel driver for Sony IMX462, a 2 MP 1/2.8" STARVIS back-side illuminated CMOS sensor optimized for low-light and night-vision applications.

Driver capabilities:

- 1920×1080 up to 120 fps
- 10-bit and 12-bit RAW output
- 2-lane and 4-lane MIPI CSI-2, single or dual camera
- HCG (High Conversion Gain) mode for improved low-light SNR
- Color and mono with calibrated Argus ISP tuning

![Kurokesu camera modules connected to Jetson Orin NX developer kit over CSI ribbon cables.](./docs/kurokesu-on-jetson.jpg)

*IMX462 camera modules are available at [kurokesu.com](https://www.kurokesu.com/item/462C-CSI)*

## Install

Install required tools:

```bash
sudo apt install -y --no-install-recommends dkms
```

Clone this repository:

```bash
cd ~
git clone https://github.com/Kurokesu/imx462-jetson-driver.git
cd imx462-jetson-driver/
```

Run install script:

```bash
sudo ./install.sh
```

Install script:

- Fetches NVIDIA device tree headers required for build
- Builds and installs kernel module via [DKMS](https://github.com/dell/dkms)
- Builds and copies device tree overlay (`.dtbo`) to `/boot`
- Installs [ISP tuning](#isp-tuning) to `/var/nvidia/nvcam/settings/`
- Installs udev rule [keeping camera RTCPU awake](#rtcpu-keep-awake)

> [!NOTE]
> `install.sh` selects color ISP tuning for both ports. For mono sensor, switch to [mono tuning](#mono-sensor).

Use Jetson-IO to configure CSI connector:

```bash
sudo /opt/nvidia/jetson-io/jetson-io.py
```

Navigate through the menu:

1. Configure Jetson CSI Connector (named "22pin" on 6.2.2+, "24pin" on 6.2.1)
2. Configure for compatible hardware
3. Select port configuration:

    - `Camera IMX462-A` - cam0 (2-lane)
    - `Camera IMX462-C` - cam1 (4-lane)
    - `Camera IMX462 Dual` - cam0 (2-lane) + cam1 (4-lane)

    ![Jetson-IO menu with Camera IMX462 Dual selected.](./docs/jetson-io-tool.png)

4. Save pin changes
5. Save and reboot to reconfigure pins

After reboot, verify sensor is detected:

```bash
sudo dmesg | grep imx462
```

Expected output (dual):

```
nv_imx462: module verification failed: signature and/or required key missing - tainting kernel
imx462 9-001a: tegracam sensor driver:imx462_v2.0.6
tegra-camrtc-capture-vi tegra-capture-vi: subdev imx462 9-001a bound
imx462 10-001a: tegracam sensor driver:imx462_v2.0.6
tegra-camrtc-capture-vi tegra-capture-vi: subdev imx462 10-001a bound
```

*Signature warning is expected since DKMS modules are unsigned.*

## Image output

Sensor modes, selected with Argus `sensor-mode` or V4L2 `sensor_mode`:

| Mode | Resolution | Port | Lanes | Bit depth | V4L2 format | Data rate / lane | Max fps |
| ---- | ---------- | ---- | ----- | --------- | ----------- | ---------------- | ------- |
| 0    | 1920×1080  | cam0 | 2     | 10        | `RG10`      | 891 Mbps         | 60 fps  |
| 1    | 1920×1080  | cam0 | 2     | 12        | `RG12`      | 891 Mbps         | 60 fps  |
| 0    | 1920×1080  | cam1 | 4     | 10        | `RG10`      | 891 Mbps         | 120 fps |
| 1    | 1920×1080  | cam1 | 4     | 12        | `RG12`      | 445.5 Mbps       | 60 fps  |

*Without `sensor-mode`, `nvarguscamerasrc` picks last mode that fits requested resolution and frame rate.*

### GStreamer

Single:

```bash
gst-launch-1.0 -e nvarguscamerasrc sensor-id=0 ! \
   'video/x-raw(memory:NVMM),width=1920,height=1080,framerate=30/1' ! \
   nv3dsink
```

Dual (cam0 maps to `sensor-id=0`, cam1 to `sensor-id=1`):

```bash
gst-launch-1.0 -e \
   nvarguscamerasrc sensor-id=0 ! \
      'video/x-raw(memory:NVMM),width=1920,height=1080,framerate=30/1' ! \
      nv3dsink \
   nvarguscamerasrc sensor-id=1 ! \
      'video/x-raw(memory:NVMM),width=1920,height=1080,framerate=30/1' ! \
      nv3dsink
```

Stream cam1 at 120 fps (C overlay):

```bash
gst-launch-1.0 -e nvarguscamerasrc sensor-id=0 ! \
   'video/x-raw(memory:NVMM),width=1920,height=1080,framerate=120/1' ! \
   nv3dsink
```

> [!IMPORTANT]
> `nvarguscamerasrc` copies frames through VIC, which caps Argus at about 60 fps on default clock. With VIC `performance` governor enabled, Orin NX 16 GB reaches 120 fps in 25 W power mode or higher. At 15 W JetPack 6 tops out at about 105 fps, JetPack 7.2.2 reaches 120 fps.

<details>
<summary>VIC governor</summary>

Enable VIC `performance` governor and keep it across reboots:

```bash
echo performance | sudo tee /sys/class/devfreq/15340000.vic/governor
sudo mkdir -p /etc/systemd/system/nvpower.service.d
sudo tee /etc/systemd/system/nvpower.service.d/vic-performance.conf <<'EOF'
[Service]
ExecStartPost=/bin/sh -c "echo performance > /sys/class/devfreq/15340000.vic/governor"
EOF
```

</details>

### nvgstcapture

NVIDIA interactive Argus capture tool:

```bash
nvgstcapture-1.0 --sensor-id 0
```

### Raw V4L2

Install `v4l-utils` and OpenCV:

```bash
sudo apt install -y v4l-utils
sudo apt install -y python3-opencv
```

> [!IMPORTANT]
> With dual overlay, NVIDIA maps cam1 to `/dev/video0` and cam0 to `/dev/video1`.

Stream raw 10-bit data to file (for 12-bit use `sensor_mode=1` with `pixelformat=RG12`):

```bash
v4l2-ctl -d /dev/video0 \
   --set-ctrl bypass_mode=0,sensor_mode=0,override_enable=1 \
   --set-ctrl frame_rate=30000000,exposure=10000,gain=150 \
   --set-fmt-video=width=1920,height=1080,pixelformat=RG10 \
   --stream-mmap --stream-skip=10 --stream-count=1 \
   --stream-to imx462_1080p.raw --verbose
```

*`override_enable=1` applies frame rate, exposure and gain. Without it sensor runs mode defaults. Frame rate is in fps × 1000000, exposure in µs and gain in 0.1 dB.*

Stream cam1 at 120 fps. Frame rate limit follows active mode, so select 10-bit format first:

```bash
v4l2-ctl -d /dev/video0 --set-ctrl sensor_mode=0 \
   --set-fmt-video=width=1920,height=1080,pixelformat=RG10
v4l2-ctl -d /dev/video0 \
   --set-ctrl bypass_mode=0,sensor_mode=0,override_enable=1 \
   --set-ctrl frame_rate=120000000,exposure=5000,gain=150 \
   --set-fmt-video=width=1920,height=1080,pixelformat=RG10 \
   --stream-mmap --stream-skip=10 --stream-count=1 \
   --stream-to imx462_1080p_120fps.raw --verbose
```

View raw file:

```bash
python3 view_raw.py ./imx462_1080p.raw
python3 view_raw.py --mono ./imx462_1080p.raw  # mono sensor
python3 view_raw.py --bit-depth 12 ./imx462_1080p.raw  # 12-bit mode
```

## HCG mode

IMX462 supports High Conversion Gain (HCG) mode for improved signal-to-noise ratio in low-light conditions. Default is Low Conversion Gain (LCG).

Enable HCG:

```bash
echo 1 | sudo tee /sys/module/nv_imx462/parameters/hcg_mode
```

Switch back to LCG:

```bash
echo 0 | sudo tee /sys/module/nv_imx462/parameters/hcg_mode
```

## Test mode

IMX462 has a built-in test pattern generator for verifying data validity.

Enable test pattern:

```bash
# Horizontal color-bar chart example (test_mode = 2)
echo 2 | sudo tee /sys/module/nv_imx462/parameters/test_mode
```

Turn test pattern off:

```bash
echo 0 | sudo tee /sys/module/nv_imx462/parameters/test_mode
```

| Test pattern code | Description |
| ----------------- | ----------- |
| 0 | Off |
| 1 | Sequence Pattern 1 |
| 2 | Horizontal Color-bar Chart |
| 3 | Vertical Color-bar Chart |
| 4 | Sequence Pattern 2 |
| 5 | Gradation Pattern 1 |
| 6 | Gradation Pattern 2 |
| 7 | 000h/555h Toggle Pattern |

## ISP tuning

`install.sh` installs color tuning for both ports to `/var/nvidia/nvcam/settings/` and retires global `camera_overrides.isp` to `camera_overrides.isp.bak`.

To restore default ISP parameters, remove tuning files and restart Argus:

```bash
sudo rm /var/nvidia/nvcam/settings/kurokesu_*462CSI*
sudo systemctl restart nvargus-daemon
```

### Mono sensor

Switch port to mono tuning:

```bash
cd /var/nvidia/nvcam/settings
sudo ln -sf kurokesu_462CSI_mono.isp kurokesu_front_462CSI.isp  # cam0
sudo ln -sf kurokesu_462CSI_mono.isp kurokesu_rear_462CSI.isp   # cam1
sudo systemctl restart nvargus-daemon
```

On JetPack 7.2.0 and 7.2.1, Argus reads NITO. Copy mono NITO too, `.isp` link stays ready for upgrade to 7.2.2:

```bash
cd /var/nvidia/nvcam/settings
sudo cp kurokesu/kurokesu_462CSI_mono_front.nito kurokesu_front_462CSI.nito  # cam0
sudo cp kurokesu/kurokesu_462CSI_mono_rear.nito kurokesu_rear_462CSI.nito    # cam1
sudo systemctl restart nvargus-daemon
```

*To switch back to color, drop `_mono` from file names. Reinstall keeps selected tuning.*

> [!NOTE]
> NVIDIA made NITO default Argus tuning format in JetPack 7.2.0 and returned to `.isp` files in 7.2.2.

## RTCPU keep-awake

On JetPack 6 camera RTCPU suspends after 5 s idle and redoes NVCSI calibration on resume. When that fails, next Argus (`nvarguscamerasrc`) launch gets no frames until reboot:

```
SCF: Error InvalidState: Timeout!! Skipping requests on sensor GUID 0 ...
```

`install.sh` installs `udev/99-camera-rtcpu.rules` to keep RTCPU awake, as NVIDIA [suggests](https://forums.developer.nvidia.com/t/issue-about-nvcsi/299349). Manual alternative, lasts until reboot:

```bash
echo on | sudo tee /sys/devices/platform/bc00000.rtcpu/power/control
```

## Uninstall

Pick another camera module in Jetson-IO or boot without overlays:

```bash
sudo sed -i 's/^DEFAULT .*/DEFAULT primary/' /boot/extlinux/extlinux.conf
```

Run uninstall script, then reboot:

```bash
cd ~/imx462-jetson-driver
git pull
sudo ./uninstall.sh
```

*`uninstall.sh` ships with 0.5.0 and later.*

## Development builds

For manual builds without DKMS:

```bash
make              # build everything (dtbo + kernel module)
sudo make install # copy dtbo to /boot, rmmod + insmod
```

> [!NOTE]
> Module is loaded immediately via `insmod` but won't persist across reboots. Use `sudo ./install.sh` for permanent installation via DKMS.

Individual targets:

```bash
make dtbo      # build only the device tree overlay
make module    # build only the kernel module
make clean     # remove build artifacts
```

Build artifacts are placed in `./build`.
