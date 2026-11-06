# Wireless Setup & Management

The wireless setup allows you to connect all your pedals to your PC wirelessly using Espressif's high-speed **ESP-NOW** protocol operating in **100% Pure Static Unicast Mode**. It requires fewer cables, avoids cable clutter on your sim rig, and provides low-latency telemetry and force feedback communication.

All control boards (V3, V4, V5, V6, Gilphilbert PCBA, and Speedcrafter) are wireless capable.

---

# Architecture & Features

<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/0e9bf3d31d0101a9094c2462bcd1def5f8434004/Images/wikipage/wiki-connection-wireless.png" width="900">

* **Pure Static Unicast (No Broadcast)**: Every pedal and Bridge module uses its permanent, factory-burned eFuse hardware MAC address. Packets are addressed directly to the target device's MAC.
* **Multi-Rig Isolation**: Multiple simulator rigs operating in the same room or household will never interfere with each other.
* **USB-HID Wireless Controller (Bridge)**: The wireless controller connects to the PC via USB and enumerates directly as a high-speed USB-HID joystick (`DIY_FFB_PEDAL_JOYSTICK`). No CDC COM port configuration is required for the bridge.
* **Dedicated EEPROM Partition**: MAC routing tables and the active Wi-Fi channel are stored in a dedicated EEPROM partition (offset 0), completely separated from motion profiles. Once paired, pedals and bridge **retain their pairing across firmware updates**.

### Supported Hardware for the Wireless Bridge
* [ESP32-S3-Dev-Kit](https://www.amazon.com/Teyleten-Robot-ESP32-S3-DevKitC-1-N8R2-Development-Integrates/dp/B0B6HT7V7P)
* [WaveShare ESP32-S3 N8R8 module](https://www.waveshare.com/esp32-s3-dev-kit-n8r8.htm)
* Custom USB dongle with ESP32-S3 on board

---

# Pairing & Setup Workflow

Pairing and pedal assignment is performed through the **Wireless Management** tab in the SimHub DIY FFB Pedal plugin.

<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/develop/docs/media/images/simhub_system_wireless_tab.png" width="700">

> [!IMPORTANT]
> **USB COM vs. Wireless Priority during Pairing:**  
> When a pedal is connected to the PC via a USB cable for initial pairing, **"Wireless Communication" must be temporarily toggled OFF** in that pedal's tab in SimHub.  
> This ensures the USB COM port is actively used so hardware MAC queries and EEPROM synchronization can complete quickly and reliably.

---

### Step-by-Step Pairing Guide

```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant Plugin as SimHub Plugin (System -> Wireless)
    participant Bridge as ESP32 Bridge (USB HID)
    participant Pedals as Pedals (USB COM)

    User->>Plugin: Open "System -> Wireless"
    User->>Plugin: Click "Auto-Detect"
    Plugin->>Bridge: Query Hardware MAC (USB HID)
    Plugin->>Pedals: Query Hardware MAC (USB COM)
    Bridge-->>Plugin: Return Factory MAC & State
    Pedals-->>Plugin: Return Factory MAC & State
    Plugin->>User: Populate Table (Bridge, Clutch, Brake, Throttle)
    User->>Plugin: Select Wi-Fi Channel (e.g. Ch 11)
    User->>Plugin: Click "Sync to All Devices"
    Plugin->>Bridge: Write MAC Table to EEPROM
    Plugin->>Pedals: Write MAC Table to EEPROM
    Bridge-->>Plugin: Ack & Apply Static Unicast Peer
    Pedals-->>Plugin: Ack & Apply Static Unicast Peer
    Plugin->>User: "Sync complete! Devices paired."
```

#### 1. Connect Devices via USB
* Plug the **ESP32-S3 Wireless Bridge** into your PC via USB. It will automatically be detected as `USB-HID Online`.
* Connect the **pedal(s)** to your PC using a USB-C cable (one at a time or all together via a USB hub).

#### 2. Set Pedal Connection to USB in SimHub
* In SimHub, navigate to the specific pedal tab (e.g. **Brake**, **Throttle**, or **Clutch**).
* Set **"Wireless Communication" to OFF**.
* Select the pedal's COM port from the dropdown and click **Connect**. Ensure the pedal is actively connected via USB.

#### 3. Open Wireless Management
* In SimHub, go to the **SYSTEM** tab at the top right, then select the **Wireless** sub-tab.

#### 4. Auto-Detect Hardware MACs
* Click the **"🔍 Auto-Detect"** button.
* The plugin will query all connected USB devices and automatically populate the factory hardware MAC addresses for `BRIDGE`, `CLUTCH`, `BRAKE`, and `THROTTLE`.
* You can click the **"🔔 Beep"** button next to any pedal row to trigger an acoustic or vibration confirmation on the physical pedal.

#### 5. Select Wi-Fi Channel
* In the top-right dropdown, select your preferred Wi-Fi channel (channels 1 through 13).  
* Channel **11** is selected by default and works well in most environments.

#### 6. Synchronize Configuration to All Devices
* Click **"💾 Sync to All Devices"**.
* The plugin validates the MAC table (ensuring the Bridge MAC is present and there are no duplicate addresses) and writes the routing table and channel settings into the EEPROM of the Bridge and all connected pedals.
* Once complete, the status banner will confirm: *"Sync complete! Devices paired."*

#### 7. Switch to Wireless Operation
* Disconnect the USB-C cables from the pedals (the pedals now only need DC power).
* In SimHub, return to each pedal's tab and toggle **"Wireless Communication" to ON**.
* The pedals will now link to the Wireless Bridge via static unicast ESP-NOW.

> [!TIP]
> You only need to run this pairing procedure **once**. Because the MAC routing table is permanently stored in the dedicated EEPROM partition, pedals retain their pairing even after rebooting or updating firmware.

---

# Joystick Output

The Wireless Bridge provides a Windows Game Controller device with the following default axes:

| Axis | Function |
| ----:|:-------- |
| Rx   | Brake |
| Ry   | Clutch |
| Rz   | Throttle |
| X    | Rudder |
| Y    | Rudder left brake |
| Z    | Rudder right brake |

The joystick appears automatically in Windows Game Controllers (`joy.cpl`) and games without requiring third-party tools like vJoy.

---

# Wi-Fi Channel & Signal Monitoring

* **Signal Strength (RSSI)**:  
  In the **System -> Wireless** tab, the **WIRELESS** column displays real-time signal strength (e.g., `-45 dBm` = Excellent, `-70 dBm` = Good, `-85 dBm` = Weak).
* **Changing Channels**:  
  If you experience packet drops due to local 2.4 GHz interference, select a new channel from the Wi-Fi Ch dropdown in SimHub and click **"Sync to All Devices"** while the devices are connected via USB.

---

# Troubleshooting & Status Indicators

### Common Issues
* **Pedal stuck on "Read Pedal Config" when using wireless:**  
  * Most common cause: The Bridge MAC was not written to the pedal's EEPROM (e.g. if the pedal was synced while the Bridge was unplugged).
  * Check the boot log via USB serial: if `[MAC] Configured Bridge MAC` displays `00:00:00:00:00:00`, reconnect both Bridge and pedal via USB, click **"Auto-Detect"**, and run **"Sync to All Devices"** again.
* **Auto-Detect does not find the pedal:**  
  * Verify that the pedal is connected via USB and **"Wireless Communication" is toggled OFF** in its pedal tab.
  * Click **"Read Device"** to manually read the connected board's stored configuration.

### ESP-NOW Error Codes
| Error Code | Description |
| ----------:|:----------- |
| 11 | Servo tuning parameter updated; restart servo |
| 12 | Servo lost connection |
| 101 | ESP-NOW config payload type error |
| 102 | ESP-NOW config version error |
| 103 | ESP-NOW config CRC error |
| 111 | ESP-NOW action payload type error |
| 112 | ESP-NOW action version error |
| 113 | ESP-NOW action CRC error |

### Bridge Connect LED Status (Waveshare ESP32-S3 N8R8)
| Color | Status |
| -----:|:------ |
| White | No pedal connected |
| Red | Clutch connected |
| Orange | Brake connected |
| Cyan | Clutch and Brake connected |
| Yellow | Throttle connected |
| Blue | Clutch and Throttle connected |
| Green | Brake and Throttle connected |
| Purple | Clutch, Brake, and Throttle connected |
| Flashing Red | Bridge in pairing mode |

### Bridge Connect LED Status (Custom Dongle)
| Color | Status |
| -----:|:------ |
| White | No pedal connected |
| Red | Pedal connected |
