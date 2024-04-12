
# Log the loadcell readings to file
1. Open the Simhub plugin
2. enable "Advanced mode"
3. Select debug flag 0 = 64
4. Send config to pedal
5. Enable "Dump Pedal Response"



![image](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/a0855861-c2d0-431c-bc3c-e7a9a876218d)

Certain pedal states will be loged to file. The file can be found in the {SimHub installation path}\PluginsData\Common\output_2.txt<br>

output_0: Clutch
output_1: Brake
output_2: Throttle

In my case the log file for throttle is located here:
C:\Program Files (x86)\SimHub\PluginsData\Common\output_2.txt


File overview
![image](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/2a131beb-172f-4bba-bbb0-e4f61aaf21d3)


# Visualize the data
[Plotly online](https://chart-studio.plotly.com/create/#/)

# Calibrate the loadcell

Place calibrated weight on loadcell road<br>
![image](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/e54539c8-3629-4234-b9cd-43f5052855f2)

Plot the "pedalForce_raw_fl32" over cycles. Check how much it changed, when weight is applied on loadcell vs not. Adjust the slider accordingly:
![image](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/fb8d6687-384b-4131-82bf-720dea7213d7)

# Finish
1. Disable "Dump Pedal Response"
2. Select debug flag 0 = 0
3. Send config to pedal
