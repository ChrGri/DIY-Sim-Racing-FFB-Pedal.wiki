


# Log the loadcell readings to file
Please refer to [README](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/develop/Validation/README_visualizePedalLogs.md) on how to export the pedal logs.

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
