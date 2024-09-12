# Firmware
Each board has a microcontroller from the ESP32 family. These microcontrollers require programming before they know what to do so before they will work, you must flash the firmware, which is the program, to the microcontroller.

| PCB                      |Binary file archive          | Description                                                    |
|:-------------------------|:----------------------------|:---------------------------------------------------------------|
| V3 PCB                   | esp32_0.zip                 | For control PCB with ESP32 module board                        |
| V4 PCB                   | esp32s3.zip                 | Firmware for the ESP32-S3 module board                         |
| Gilphilbert control board [Link](https://github.com/gilphilbert/DIY-Sim-Racing-FFB-Pedal-PCBs/tree/main)| esp32s3-gilphilbert.zip     | Custom control PCB created by Gilphilbert                      |
| Speedcrafter control PCB | esp32_speedcrafter.zip      | Custom control PCB created by SpeedcrafterVersion, Version 1.4 |                                            
| Check this page [Link](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Wireless-comunicaiton-with-Simhub#bridge-with-joystick)      | esp32s3_Bridge_With_Joy.zip | Wireless Bridge and Joystick                                           |
| Analogout_SC_D15 shield [Link](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal-Mechanical-Design/tree/main/Wiring/ESP32_analog_SC_D15_shield)  | esp32_analogout_SC_D15.zip  | Connect analog input to Simucube wheelbase D15 port            |

# Flashing firmware

## Install ESP32 driver
> [!NOTE]
> Windows requires the installation of a driver in order to write firmware to the ESP32 family

The drivers can be found [here](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

## Flashing the firmware
> [!IMPORTANT]
> It's strongly recommended to use prebuilt firmware from the main releases on this repo. Building the firmware yourself is more complicated and, unless you need to implement a new feature, unnecessary

> [!TIP]
> Unless you need access to a newer feature, or you're testing a new feature, run a full release of the firmware and not one of the development packages

## Flash prebuilt binaries via web flasher
Firmware is available [here](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/releases). The easiest way to flash the firmware is to use the [ESP webflasher](https://esp.huhn.me/). If that's not available, there is [another webflasher](https://nabucasa.github.io/esp-web-flasher/). You will need to know the location to flash each firmware component to.
### ESP32 (V3 board, wireless bridge, Speedcrafter board and analog out)
| Memory address |  File          |
|:---------------|:---------------|
| 0x1000         | bootloader.bin |
| 0x8000         | partitions.bin | 
| 0xe000         | boot_app0.bin  |
| 0x10000        | firmware.bin   |

### ESP32-S3 (V4, gilphilbert control board)
| Memory address | File
:----------------|:-------------------------:
| 0x0000         | bootloader.bin           |
| 0x8000         | partitions.bin           |
| 0xe000         | boot_app0.bin            |
| 0x10000        | firmware.bin             |

> [!TIP]
> If the pedal is constantly rebooting then check you have flashed the firmware correctly.

Firmware can be but and flashed via VS Code. Prebuilt binaries can be flashed e.g. via ESP32 webflasher.<br>

## Building from source
The source code is built for PlatformIO, an extension inside Visual Studio Code. You can find more in the [guide](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/VScode-IDE-setup)

