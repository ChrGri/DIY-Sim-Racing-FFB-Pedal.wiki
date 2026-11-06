# Updating Pedal Firmware

This guide explains how to update the firmware on your DIY Sim Racing Active Pedals and Wireless Bridge.

> [!NOTE]
> * **First-Time Flashing vs. Updating**: If you are flashing a brand new microcontroller for the first time before assembling your pedal, please refer to [[Flashing-firmware]]. If you already have working hardware and are upgrading to a newer release, follow this page.
> * **EEPROM & Calibration Safety**: Since firmware version 0.90.21+, hardware MAC tables, wireless pairing, and pedal settings are stored in dedicated EEPROM partitions. Updating the firmware does not erase your wireless pairing.

---

## Update Methods Overview

There are two primary ways to update your pedal firmware:

1. **USB Update via SimHub Plugin (Recommended & Most Direct)**: Connect the pedal to your PC with a USB-C cable and flash with a single click.
2. **Wi-Fi (OTA) Wireless Update**: Update installed pedals over the air without having to plug in USB cables on your rig.
3. **Alternative: Web Flasher**: If you do not have SimHub running, pre-built binaries can be flashed directly from your web browser.

---

## Method 1: USB Update via SimHub Plugin (Recommended)

The SimHub plugin includes an integrated flasher that automatically writes the proper firmware binary directly to the board over serial.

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

## Method 2: Wi-Fi Over-The-Air (OTA) Update

If your pedals are already mounted on your rig and wired into your simulator setup, you can update their firmware wirelessly over Wi-Fi without unmounting them or connecting USB cables.

### Steps:
1. Power on your pedals and ensure SimHub is connected.
2. In SimHub, navigate to the **Pedal Tab** for the pedal you wish to update (e.g. **Brake** or **Throttle**).
3. Click the **Wi-Fi Update** (or **OTA Update**) button.
4. In the OTA Flasher window:
   * **Select Firmware**: Choose from the embedded firmware list matching your hardware, or select **Custom Local Firmware...** and click **Browse** to select a custom `firmware.bin`.
   * **Network Settings**: Verify your Wi-Fi SSID and Password if prompted, or connect to the pedal's Wi-Fi update network (`FFBPedal<Role>`, default password: `pedaladmin`).
5. Click **Start Update**.
6. The plugin will upload `firmware.bin` to the pedal. Once the transfer completes, the pedal will reboot automatically into the new version.

> [!WARNING]
> During an OTA update, **only flash `firmware.bin`**. Do not upload bootloader or partition files via OTA, as doing so can corrupt system partitions.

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
1. **Verify Connection**: Check the pedal status in the SimHub plugin to ensure telemetry and force feedback are communicating.
2. **Pedal Configuration**: After major version updates, open the pedal settings in SimHub and click **Send Config to Pedal** to ensure your curves and settings match the updated config schema.
3. **Wireless Pairing**: If you use wireless pedals, verify that the pedal links to the bridge without issues. No re-pairing is needed as MAC address configurations are preserved.
