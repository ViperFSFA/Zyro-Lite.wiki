# Flashing and Installation

There are two primary ways to install Zyro-Lite on your LilyGO T-Deck Plus:

---

## Method 1: Web Serial Flasher (Recommended)

No drivers or terminal required.

1. Open **Google Chrome** or **Microsoft Edge** on your desktop.
2. Go to **[viperfsfa.com/firmware](https://viperfsfa.com/firmware)**.
3. Connect your T-Deck Plus to your PC via a USB-C data cable.
4. Click **Connect Device** and select your ESP32-S3 COM port.
5. Choose **Full Install** (for new installs) or **App Only Update** (for upgrades).
6. Click **Flash Firmware** and wait for the green completion message.

> **Tip:** If the flasher fails to detect your device, hold down the **Trackball** or **Boot Button** while plugging the USB cable in to force ESP32-S3 ROM Download Mode.

---

## Method 2: Command Line (`esptool.py`)

If you prefer flashing via Python and terminal:

### 1. Download Release Files
Download the 4 binary files from the latest [GitHub Release](https://github.com/ViperFSFA/Zyro-Lite/releases):
- `bootloader.bin`
- `partitions.bin`
- `boot_app0.bin`
- `firmware.bin`

### 2. Run the Flash Command
Replace `COM5` with your actual serial port (`/dev/ttyACM0` on Linux/macOS):

```bash
esptool.py --chip esp32s3 --port COM5 --baud 921600 write_flash \
  0x0000  bootloader.bin \
  0x8000  partitions.bin \
  0xe000  boot_app0.bin \
  0x10000 firmware.bin