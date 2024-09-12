# Setting up the development environment
We use PlatformIO for firmware development for this project. PlatformIO is an advanced development environment for microcontrollers built into Microsoft's Visual Studio Code, a free and (somewhat) open source development IDE.
## Visual Studio Code
Install [Visual Studio Code](https://code.visualstudio.com/).

> [!NOTE]
> There are fully open source forks of Visual Studio Code such as VSCodium. Please be aware that these forks cannot access extensions from the Microsoft Visual Studio Code library, such as PlatformIO. It is possible to use these forks, but it does take some extra work to install PlatformIO into these tools.

## PlatformIO
Install [PlatformIO](https://platformio.org/install/ide?install=vscode) in Visual Studio Code

> ![TIP]
> When you restart VS Code for the first time after the PlatformIO extension is installed, it will install and build the development environment which will take a moment. Wait until it is complete before attempting to open the project.

## Obtaining the code
Git can be install from [there](https://git-scm.com/download/win)

# Opening and building the project
1. Clone the repo `git clone https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal.git` 
2. Open Visual Studio Code
3. Select the PlatformIO tab on the left and select "Open"

> ![TIP]
> When you open a project in PlatformIO, it will download the appropriate libraries and install the buildchain required to build the firmware. You must wait for this to finish before you attempt to build the project

4. In the folder where you cloned the repo to, open the folder called "ESP32" (this is the pedal firmware) 
5. In the PlatformIO tab, you will see a list of build targets (ESP32, ESP32-S3, gilphilbert, etc.). Select the appropriate one and click "Build"

![image](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/0aa4940e-8243-4ac7-a82f-6b93c108f8ca)

6. Select upload port if it's not automatically selected for you
![image](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/ad2fbd1a-79bf-4bb0-8c90-69157239f9c2)

7. Select "Upload" in the PlatformIO tab

# iSV57 Servo tuning

## Servo parameters
https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/main/StepperParameterization/ServoParameterization.md

## Testing
https://github.com/srinn/isv57t-test-for-fun

# ESP32-S3 specific development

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