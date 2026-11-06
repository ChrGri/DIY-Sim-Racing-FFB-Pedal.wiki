# Updating Pedal Firmware

This guide explains how to update the firmware on your DIY Sim Racing Active Pedals and Wireless Bridge.

> [!NOTE]
> * **First-Time Flashing vs. Updating**: If you are flashing a brand new microcontroller for the first time before assembling your pedal, please refer to [[Flashing-firmware]]. If you already have working hardware and are upgrading to a newer release, follow this page.
> * **EEPROM & Calibration Safety**: Since firmware version 0.90.21+, hardware MAC tables, wireless pairing, and pedal settings are stored in dedicated EEPROM partitions. Updating the firmware does not erase your wireless pairing or calibration.

---

## Update Methods Overview

There are two integrated ways to update your pedal firmware directly from the SimHub plugin:

1. **Wi-Fi (OTA) Wireless Update (Most Convenient)**: Update pedals directly over your local Wi-Fi network without connecting any USB cables to the pedals.
2. **USB Update via SimHub Plugin**: Connect the pedal to your PC with a USB-C cable and flash with a single click.
3. **Alternative: Web Flasher**: Browser-based flashing tool for recovery or standalone updates.

---

## Method 1: Wi-Fi Over-The-Air (OTA) Update via SimHub Plugin

With the modern OTA system, **you do NOT need to disconnect your PC's Wi-Fi or manually connect to a pedal access point**. Your PC stays on your normal local network, and the SimHub plugin handles the entire OTA process automatically.

### How it works:
1. Ensure your pedals are powered on and connected to SimHub (either wirelessly via the Bridge or via USB).
2. In SimHub, navigate to the specific **Pedal Tab** for the pedal you want to update (e.g. **Brake**, **Throttle**, or **Clutch**).
3. Click the **Wi-Fi Update** (OTA) button under the pedal settings.
4. The **WLAN OTA Firmware Flasher** window will open:
   * **ESP32 Hostname or IP Address**: Leave at default `pedal_ota.local` (or enter the pedal's local IP if you prefer static addressing).
   * **WiFi SSID**: Enter your local **2.4 GHz-only** Wi-Fi network name (SSID). *(Note: 2.4G/5G hybrid SSIDs are not supported and will not work)*.
   * **WiFi Password**: Enter your home Wi-Fi password. (Credentials are saved in SimHub settings for future updates).
   * **Firmware Version**: Select the desired firmware package from the dropdown, or choose **"Custom Local Firmware..."** and click **Browse** to select a custom `firmware.bin`.
5. Click **"🚀 Start WiFi OTA Update"**.

### What happens automatically:
* SimHub sends an OTA wake-up packet containing your Wi-Fi credentials to the pedal (sent over USB or over the wireless bridge via ESP-NOW).
* The pedal stops the motor, connects to your local 2.4 GHz Wi-Fi network, and enters OTA flash mode.
* The plugin automatically discovers the pedal on your local network using mDNS (`pedal_ota.local`).
* The plugin's built-in `espota` tool streams the new `firmware.bin` directly to the pedal.
* Once the progress bar reaches 100%, a *"WiFi Update successful!"* dialog will appear, and the pedal will automatically reboot into the new firmware.

> [!WARNING]
> **OTA requires a dedicated 2.4 GHz-only Wi-Fi SSID.**
> Combined 2.4 GHz / 5 GHz hybrid SSIDs (Band Steering / Smart Connect) will fail to connect. Please ensure your router broadcasts a separate, dedicated 2.4 GHz-only SSID for the pedals.

---

## Method 2: USB Update via SimHub Plugin

If you prefer a direct wired connection, or if your pedal cannot reach your local 2.4 GHz Wi-Fi network, you can flash via USB:

https://github.com/user-attachments/assets/dba410da-a97c-4fcd-8a7b-123ede5bb8eb

### Steps:
1. Connect the pedal (or Wireless Bridge) to your PC using a USB-C cable.
2. In SimHub, navigate to the **SYSTEM** tab at the top right.
3. In the bottom-left corner under **System Settings**, click the **USB Flash** button.
4. In the *USB Firmware Flasher* window:
   * Select the **COM Port** for your connected device.
   * Under **Hardware**, choose your specific board model (e.g. `ESP32-S3 Gilphilbert`, `V4 / ESP32-S3`, `V3 / ESP32`, or `Wireless Bridge`).
5. Click **Flash Firmware**.
6. The flasher console will show real-time progress. Wait until the *"Success"* notification appears.
7. The pedal will automatically reboot into the updated firmware.

> [!TIP]
> **Gilphilbert PCBA & ESP32-S3 Bootloader**:
> If the board does not automatically enter flash mode, you can click the **Bootloader** button in the SimHub pedal tab, or hold the physical **BOOT** button on the PCB while plugging in the USB cable.

---

## Method 3: Web Flasher (Browser Recovery)

If you need to update or recover firmware outside of SimHub:
1. Open the [DIY FFB Web Flasher](https://gilphilbert.github.io/pedal-flasher/) (or [ESP Web Flasher](https://esp.huhn.me/)).
2. Connect your pedal via USB and put the board into flashing mode if required.
3. Click **Connect** and choose the corresponding COM port.
4. Select your board type and choose the **Stable** release firmware package.
5. Click **Flash Firmware**.

---

## Post-Update Checklist

After updating your firmware:
1. **Verify Connection**: Check the pedal status in the SimHub plugin to ensure telemetry and force feedback are communicating properly.
2. **Pedal Configuration**: After major version updates, open the pedal settings in SimHub and click **Send Config to Pedal** to ensure your curves and settings match the updated config schema.
3. **Wireless Pairing**: If you use wireless pedals, verify that the pedal links to the bridge without issues. No re-pairing is needed as MAC address configurations are preserved in EEPROM.
