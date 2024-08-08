# ESP32S3 Sync out

## ESP32S3 <br>
There are 2 USB C port on the board, left one is USB-OTG for HID output, and right one is serial chip output.<br>
The model can refer to [Here](https://www.amazon.com/YEJMKJ-Development-ESP32-S3-DevKitC-1-N16R8-ESP32-S3-WROOM-1-Microcontroller/dp/B0CRRNLTPD).<br>

The binary file is built when release, there is an esp32s3_espmaster.zip in release package after Release 85.<br>
The bin file can be flashed with webflasher, [here](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal?tab=readme-ov-file#flash-prebuilt-binaries-via-web-flasher) with specfic address.<br>
Memory address            |  File
:-------------------------:|:-------------------------:
| 0x0000 | bootloader.bin |
| 0x8000 | partitions.bin | 
| 0xe000 | boot_app0.bin |
| 0x10000 | firmware.bin |

## Usage<br>
the ESPNow sync is now default, no need to enable them.<br>
Just plug in the flashed ESP32S3 usbotg port to PC, there is a 8-axis devices.<br>
Axis X,Y and Z is for brake, clutch and throttle.<br>
Axis Rx is for Rudder.<br>
Axis Ry and Rz are for rudder brake.<br>
