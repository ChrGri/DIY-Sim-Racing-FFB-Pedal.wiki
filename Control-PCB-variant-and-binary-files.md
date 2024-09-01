# PCB with Binary file variants<br>

|Binary Files              |PCB                        |                          |
|:-------------------------:|:-------------------------:|:-------------------------|
| esp32_0.zip | V3 PCB|For control PCB with ESP32 module board|
| esp32_speedcrafter.zip| Speedcrafter control PCB | Custom control PCB created by SpeedcrafterVersion, Version 1.4 |
| esp32_bridge.zip| n/a| For ESPNow wireless bridge, simple ESP32 module board with CP2102 serial chip on it.|
| esp32_analogout_SC_D15.zip| Analogout_SC_D15 shield |Directly analog input to SC wheelbase D15 port.|
| esp32s3.zip| V4 PCB |For control PCB with ESP32S3 module board|
|esp32s3-gilphilbert.zip| Gilphilbert control PCB |Custom control PCB created by Gilphilbert|
| esp32s3_joystickreceiver.zip| n/a |For ESPNow wireless joystick, simple ESP32S3 module all can flash in|

## Flashing code into control board<br>

## Install ESP32 driver <br>
The drivers can be found here [here](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers).<br>

## Firmware generation and flashing<br>
Firmware can be built and flashed via VS Code. Prebuilt binaries can be flashed e.g. via ESP32 webflasher.<br>

## Built from source (via VS Code)<br>
See this [guide](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/VScode-IDE-setup).<br>

## Flash prebuilt binaries via web flasher<br>
The binaries are available [here](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/releases). They can be flashed via the ESP [webflasher](https://esp.huhn.me/). Another [Webflasher](https://nabucasa.github.io/esp-web-flasher/).
### ESP32
Memory address            |  File
:-------------------------:|:-------------------------:
| 0x1000 | bootloader.bin |
| 0x8000 | partitions.bin | 
| 0xe000 | boot_app0.bin |
| 0x10000 | firmware.bin |

### ESP32S3
Memory address            |  File
:-------------------------:|:-------------------------:
| 0x0000 | bootloader.bin |
| 0x8000 | partitions.bin | 
| 0xe000 | boot_app0.bin |
| 0x10000 | firmware.bin |

