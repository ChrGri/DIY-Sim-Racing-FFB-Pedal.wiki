Below you can find answers to some of the most common questions that get asked

## I want to build the pedal, how many different PCBs do I need?
Eahc pedal needs one control board at a minimum. The control boards all offer wired (USB) and wireless connectivity. The type of wired and wireless connectivity is different for each board, so make sure you read up on the different PCBs on the home page of the Wiki. If you're planning on using [[Wireless-setup][wireless], you will also need a Wireless Controller for the pedals to connect to. It's strongly recommend that you use a Power PCB as well, since this can prevent damage to the servo in extreme cases. That's two PCBs per pedal (control and power) and an optional wireless controller.

## I flashed the firmware and plugged the board in but it doesn't work, what do I do now?
First of all, don't panic! You can't "brick" the pedal, so you can fix it for sure. First of all, head over to [[Electronics-setup][Electronics setup]] and make sure you followed all the steps correctly. If you've skipped any steps (like connecting the servo) then the board won't start properly. Then, check the troubleshooting section at the bottom, this may help you. Common culprits include:
- Bad soldering joints
- [Incorrect wiring](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Electronics-setup)
- [Flashing with the wrong addresses](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Flashing-firmware#flash-prebuilt-binaries-via-web-flasher)

## Could I use A, B, C, or D servo instead of ISV57T-130S?
Yes, but you will need to modify the code to adjust the control loop yourself, as we do not provide support for this.



# Log monitor 
During each boot, the pedal runs some selfchecks, calibrations and setup. It publishes the status to the Simhub plugin and can be inspected by connecting to the pedal, opening the "Pedal Log Monitor" and restarting the pedal, see <br>
<img width="400" alt="Bildschirmfoto 2024-11-01 um 20 44 36" src="https://github.com/user-attachments/assets/5cd3186e-db05-4b73-a28d-f5534d94aba3">


# Pedal state extraction and visualization
If you encounter any issue, it might be helpful to extract the pedal states. Please refer to dedicated
[README](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/develop/Validation/README_visualizePedalLogs.md).

# Check loadcell noise

## good example
After exporting the pedal state values, please check the force graph. Force fluctuations equal or below 50g indicates good electronic connection, see <br> 
<img width="300" alt="image" src="https://github.com/user-attachments/assets/de34cd59-8500-42a8-bdc2-c8d05ffbcc40"> <br>

## bad example
An example how the loadcells force readings should not look like, is depicted below <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/fe7b98c9-94a6-4003-bc02-59800ad168c0"> <br>
The image shows some spikes in the raw signal (blue curve), but also spikes in the filtered signal (red curve), which in this case were caused by the ESPnow wireless communication leading to voltage fluctuation. The spikes in the red curve nearly reached 500g.

## Reference guide
To maximize the loadcell reading quality, follow this [guide](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Improving-the-loadcell-reading).
