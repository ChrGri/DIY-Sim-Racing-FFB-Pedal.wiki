# Install the Simhub plugin
To install the plugin, simply copy the plugin DLL from the release (same as pedal firmware!) to your Simhub installation path, e.g. C:/programms (x86)/SimHub. 

Restart Simhub afterwards to make it detect the plugin. If not shown automatically, go to Simhub settings and activate the "DIY FFB pedal" plugin.

# Disable Arduino plugin port scanning
When using SimHub with these control boards, the Arduino plugin may interfere with automatic connection to the pedals or bridge. To ensure stable communication, it's recommended to prevent the plugin from scanning all COM ports: <br>
1. Open Simhub
2. Select Arduino on the left had side <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/32742e55-5e7f-4b35-a0ef-be3773247c91"> <br>
3. Select "My Hardware" <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/24ba6573-9f18-406d-973f-8f526d870280"> <br>
4. Select "Scan only selected ports" <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/48291ab0-079e-4253-8845-6f79e9237131"> <br>
5. Unselect every port, except the ones you use are using Arduinos controlled by Simhub.  <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/be004a0c-cf21-4b31-8833-9f5fc8f17415"> <br>



# Identify COM port of pedal
1. Open device manager
2. Check which COM port appears when pedal is connected to PC. For V5 PCB and V2 PCBA, this typically is named "USB-Enhanced-SERIAL (CH343)" <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/9e308361-ac2c-4970-bfd4-6505ef6475d6"> <br>


# Check if iSV57 was detected
1. Open the Simhub plugin
2. Connect to the COM port of your pedal <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/cfb947d1-3bbc-4781-9ef0-04e607c17720"> <br>
3. Open "Pedal Log Monitor" <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/6f744637-827a-4b1f-85fa-ee60e2cc7658"> <br>
4. Check the serial log on the right hand side. It should say that "iSV57 found: 1" during pedal boot. Otherwise check the servo wiring. <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/74599b7e-5833-443b-86c7-7bdbe147119a"> <br>


# Check loadcell polarity
Once the pedal succesfully homed, it should be able to move under pressure. Slightly press on the pedal faceplate to verify. If it's not reacting, slightly pull on the pedal faceplate. If its moving now, go to the Simhub plugin, enable "reverse LC reading" and restart the pedal.

![image](https://github.com/user-attachments/assets/ae45fb62-7e18-465e-a07c-f3a891cdf0ab)

# Parameterize pedal kinematic
The ESP reads the loadcell value and converts it to the [force applied at the pedal faceplate](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Pedal-kinematic). In order to do so, the ESP needs the geometry of the pedal. Please go to the Simhub plugin, open the "PEDAL KINEMTAIC" tab and adjust the values according to your pedal. <br>
![image](https://github.com/user-attachments/assets/28d04231-fe65-40bb-a42e-b122bb46a51e)

The distances in the plugin translate as follows to the following scematic:<br>
<img width="300" alt="image" src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/a380e683-da61-47ad-a3f3-8e225d94fb2d">

OA: $c_{hor}$ <br>
OC: $b$ <br>
CD: $d$ <br>
CB: $a$ <br>
AB: $c_{ver}$ <br>


# Spindle pitch
Open the Simhub plugin and set the spindle pitch. Values are given in mm. <br>
![image](https://github.com/user-attachments/assets/464a457a-9e2f-4cd8-a078-a20816715094)

Hint: SFU1605 has 5mm pitch. SFU1610 has 10mm pitch.

# Loadcell rating
Open the Simhub plugin and the loadcell rating. <br>
![image](https://github.com/user-attachments/assets/8be85698-2bf5-4956-b078-340101f053b4)

The ESP assumes 2mV/V input/output gain. You can calibrate the loadcell as shown [here](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Calibrate-loadcell).

# Tune pedal response
1. Select the control strategy. Recommended is MPC control strategy <br>
![image](https://github.com/user-attachments/assets/04012731-b497-4389-8889-19c1e09517ea)
2. When you move the MPC slider to the right, the pedal response will by slower. To the left and the pedal will feel more responsive <br>
![image](https://github.com/user-attachments/assets/e5c771eb-24bf-4e63-9c01-9acbf5b7a119)

3. Tune the filter settings. Recommended settings, see below <br>
![image](https://github.com/user-attachments/assets/8ea9f253-83c8-4840-a713-80b1f7dcf610)

# Flash servo registers
Since recommended servo register values might change over the releases, its recommended to 
1. make sure pedal is connected to host PC via COM port or bridge
2. go to servo tab
3. press reset to recommended button
4. after progress bar indicates success, power cycle pedal.

See below:

https://github.com/user-attachments/assets/657ac817-4238-4cc8-a464-4af0f73b8712



# Windows USB energy settings
## Disable USB Selective Suspend in Power Options
- Open Power Options:
- Right-click the Start button and select Power Options.
- Alternatively, go to Settings > System > Power & sleep and click on Additional power settings.

2. Change Plan Settings:
- Click Change plan settings next to your active power plan.
- Click Change advanced power settings.

3. Modify USB Selective Suspend Settings:
- In the Advanced settings window, expand USB settings > USB selective suspend setting.
- Set both On battery and Plugged in to Disabled.
- Click Apply and then OK.

![image](https://github.com/user-attachments/assets/f45b6bb2-bf5f-4d95-807a-fb53e32b293c)


## Prevent Power Management for Specific USB Devices
1. Open Device Manager:
- Press Win + X and select Device Manager.

2. Locate the USB Device:
- Expand Universal Serial Bus controllers or the category of the specific device (e.g., Human Interface Devices for keyboards/mice).

3. Change Power Management Settings:
- Right-click the device, select Properties.
- Go to the Power Management tab.
- Uncheck Allow the computer to turn off this device to save power.
- Click OK.
- Repeat this for each USB device you want to prevent from entering power-saving mode.
