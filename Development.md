# Setup IDE
## VisualStudio Code
Install [VisualStudio Code](https://code.visualstudio.com/).

## PlatformIO
Install PlatformIO in VisualStudio Code, [see](https://platformio.org/install/ide?install=vscode).
## Git installation<br>
Git can be install from [there](https://git-scm.com/download/win)

# Open project
1. Download the repo `git clone https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal.git` 
2. Open Visual Studio Code
3. Select the PlatformIO tab on the left and select "Open"
4. In the folder where you cloned the repo to, open the folder called `ESP32` (this is the pedal firmware) 
5. Run build

![image](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/0aa4940e-8243-4ac7-a82f-6b93c108f8ca)

6. Select upload port if it's not automatically selected for you
![image](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/ad2fbd1a-79bf-4bb0-8c90-69157239f9c2)


# iSV57 Servo tuning

## 1
https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/main/StepperParameterization/ServoParameterization.md

## 2
https://github.com/srinn/isv57t-test-for-fun

# ESP32-S3 development

## USB mode and serial
https://community.platformio.org/t/esp32-s3-serial-n-objects-are-silent/38449/2

## CDC on boot needs to be enabled
See https://github.com/schnoog/Joystick_ESP32S2/issues/2

https://github.com/schnoog/Joystick_ESP32S2/issues/7

## USB OTG port needs to be selected
https://github.com/schnoog/Joystick_ESP32S2/issues/7

## Detect if serial console is connected
https://github.com/espressif/esp-idf/issues/9366

## Serial DTR RTS
https://github.com/espressif/esp-idf/issues/13075

## reboot by DTR/RTS
https://docs.espressif.com/projects/arduino-esp32/en/latest/api/usb_cdc.html

## Check RTS/DTR response
https://sites.google.com/site/terminalbpp/
![image](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/5f601f35-0a5c-401d-b10e-0ee3ae351c6d)

## Backpatch to core 2
https://github.com/espressif/arduino-esp32/issues/7554