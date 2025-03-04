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