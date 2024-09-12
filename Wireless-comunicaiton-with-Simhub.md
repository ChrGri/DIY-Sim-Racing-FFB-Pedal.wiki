# Architecture
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/0e9bf3d31d0101a9094c2462bcd1def5f8434004/Images/wikipage/wiki-connection-wireless.png" Width="900"> <br>
# Bridge With Joystick<br>
The Bridge with Joystick is a device that develop for receiving and sending comunicaiton package from simhub to pedal control board, also grab the joystick data control board send out as Joystick to PC.<br>
Current support board is:<br>
1. ESP32S3 dev kit [Link](https://www.amazon.com/Teyleten-Robot-ESP32-S3-DevKitC-1-N8R2-Development-Integrates/dp/B0B6HT7V7P/ref=sr_1_3?crid=14R97F7UFQ5U4&dib=eyJ2IjoiMSJ9.bSDexkNK9M_p6SlxxE_YWop0lmf77puEbw0YKPaj9NidNWVMcRCeWCV71YvL_iPc_5QfyM2auIfjcbudNAbEUNZ72AooVcEi59kggFPWhutLAADbZV7FC00DfydbFTZK5idccyr7jD3qRjykfHAaJ-l8hePRfyOt0qsN1pztRZleVuDw09jSLmG3WnwM6lht1wBpz5Xvh3pCFFpdsHB8KlbUFQUKmhQesA3TLWS1LXc._pmcJLM_RVh2VEpiOJex8dTcCsyBGbW5kRlwz5KaL9U&dib_tag=se&keywords=ESP32S3&qid=1726098112&sprefix=esp32s3%2Caps%2C275&sr=8-3)<br>
2. WaveShare ESP32S3 N8R8 module [Link](https://www.waveshare.com/esp32-s3-dev-kit-n8r8.htm)<br>
3. Custon USB dongle with ESP32S3 on board<br>

# Connect to Wireless<br>
Wireless on the Control Board is set to default on afterpedal assignment.<br>
## Software Pedal Assignment<br>
V3, V4 and SpeedCrafter control board need apply pedal assignment by **USB connection and send config in.**<br>
Once the pedal assignment is done, please restart pedal to enable wireless function.<br>
> [!IMPORTANT]
> Pedal assignment is need re-apply after every release version update.<br>
## Hardware Pedal Assignment<br>
Gilphilbert board already built-in hardware pedal assignment, please adjust the dip switch according to below photo on the PCB.<br>
<img src="https://github.com/gilphilbert/DIY-Sim-Racing-FFB-Pedal-PCBs/blob/934762f1001fb8df7ee8210cee5c6b8157283729/images/usage/setting-pedal-type.png" Width="300"> <br>
> [!IMPORTANT]
> Only need set once to enable Wireless function, no need adjust every update.<br>
## Connect Bridge with Joystick to Simhub<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/0e9bf3d31d0101a9094c2462bcd1def5f8434004/Images/wikipage/wiki-connection-wireless-setting.png" Width="300"> <br>
In Simhub DIY FFB Dashboard, enable advanced mode, there will be a wireless tab advanced area.<br>
Connect to the com port of Bridge with Joystick(should be CH3434 enhanced serial), you can set auto connection next time by enable auto connect to bridge option.<br>
Also enable Wireless sync to pedal option for each pedal you have connected. Enabling the option will send the data from USB to bridge then goes to the air.<br>

# Joystick output
Bride with Joystick is also provide pedal joystick output function, just simply connect to USB(for ESP32S3 dev kit, you need connect to SUB-OTG port), the DIY_FFB_PEDAL_JOYSTICK will appear in the system. Dont need configure.<br>
RX is represent as Brake out.<br>
RZ is represent as Throttle out.<br>
RY is represent as Clutch out.<br>
X is represent as Rudder out.<br>
Y is represent as Rudder left brake out.<br>
Z is represent as Rudder right brake out.<br>

# Troubleshooting

## Error codes

Error Code           |  Description
:-------------------------:|:-------------------------:
| 11 | Servo Tunning parameter is updated, restart servo |
| 12 | Servo lost connection | 
| 101 | ESPNow config payload type error |
| 102 | ESPNow config version error |
| 103 | ESPNow config CRC error |
| 111 | ESPNow action payload type error |
| 112 | ESPNow action version error |
| 113 | ESPNow action CRC error |





