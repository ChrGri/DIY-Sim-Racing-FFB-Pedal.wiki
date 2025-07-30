# Updating firmware over wireless for V3 board
> [!TIP]
> This is the recommended method of updating pedal firmware as it's simple and less error prone than manually flashing firmware using web flasher

## Enable Over-The-Air (OTA)
In the SimHub plugin, find the "OTA Update" feature in the `Advanced` tab. It's disabled during normal operation and only enabled when performing a firmware update.

## Connect over WiFi
Open your PC's WiFi network selector and look for the appropriate WiFi name. The WiFi network name will be determined by the pedal type. All networks follow the naming convention FFBPedal<PEDAL_TYPE>, such as `FFBPedalBrake` for the brake pedal:

![](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/743948deef3310a9520a93e77722f1cabce4fdfd/Images/wikipage/Wiki-OTA-system_wifi_configure.png)

Click `Connect` to connect to the pedal's WiFi access point.
> [!TIP]
> It's recommended to disable Auto Connect for these networks, otherwise your PC might connect to this network instead of your own internet connection be accident!

The default password for the pedals is `pedaladmin`

## Upload firmware
After connecting to the pedal, open your browser and enter `192.168.2.1` to connect to the pedal's firmware update page.
![](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/743948deef3310a9520a93e77722f1cabce4fdfd/Images/wikipage/Wiki-OTA-uploadpage.png)

Click on the `Click to select the bin` button and an open dialog will open so you can select the new firmware

> [!WARNING]
> Only upload `firmware.bin` when updating the pedal firmware. The other files are not required when updating pedal firmware and could result in loss of configuration.

![](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/743948deef3310a9520a93e77722f1cabce4fdfd/Images/wikipage/Wiki-OTA-binfileselect.png)

Finally, click `Firmware update`. The pedal will automatically restart once the firmware upload is has completed.

# Updating over USB
You can also update the pedal over serial by using the Web Flasher or any other ESP32 flashing tool such as _esptool_. To do this, you can follow the instructions from [[Flashing-firmware]] making sure to only flash the `firmware.bin` file.

> [!WARNING]
> Only upload `firmware.bin` when updating the pedal firmware. The other files are not required when updating pedal firmware and could result in loss of configuration.

For gilphilbert's control board, you will need to manually put the board into flashing mode to flash the firmware over USB.