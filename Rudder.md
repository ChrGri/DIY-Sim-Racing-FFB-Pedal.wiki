When using the pedals for flight simulators, it's possible to use two pedals for rudder control by connecting them wirelessly. This will allow them to move together and track like a true rudder would.

> [!NOTE]
> Rudder capability requires the use of [[Wireless] wireless connectivity for your pedals. Make sure you have the pedals connected wirelessly with a wireless bridge before you attempt to enable Rudder.

# Enabling the capability
When enabled, the pedals will reset with the starting position half-way through their full movement, which allows the pedals to move back and forward together. Check that your pedal design allows enough range of motion for this.

## Steps
* Open SimHub and open the FFB Pedal plugin
* Navigatee to Rudder tab
* Adjust the Rudder effects parameter for your intend
* Enable Rudder, Plugin will send the rudder config to pedal
* The pedals will now sync wirelessly and reset to 50% of their travel as noted above
* For 3 pedal sets, system will default Throttle + Clutch as Rudder pedal.

> [!TIP]
> Since there is less travel for the pedals, you will also notice that they will feel "stiffer" as the force-travel curve is adjusted for the reduced range. It may feel odd at first if you are used to using the pedals for driving.

<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/a55a5114d42c9b90e550aa1148120d427c38a048/Images/wikipage/wiki-Rudder-1.png" width="500">

# Recommended settings and limitations
## Match pedal configs
It's strongly recommended to use the same config for both pedals. You can use the [[Profile-Binding][Profiles feature in the plugin]] to match the two pedals, and switch quickly between brake / throttle and rudder configs.

<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/9cd5ef84295401ed6c323a6f2d9885882ce1b8db/Images/wikipage/wiki-rudder-4.png" Width="600">

## Force travel curves
The Linear or Lograrithmic force-travel curve is recommmended

<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/9cd5ef84295401ed6c323a6f2d9885882ce1b8db/Images/wikipage/wiki-Rudder-2.png" Width="600">

### Control strategy
The recommended control strategy is MPC control<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/9cd5ef84295401ed6c323a6f2d9885882ce1b8db/Images/wikipage/wiki-Rudder-3.png" Width="600">

# Rudder brake
The plugin allows you to enable rudder brake mode. This is not configured in the plugin UI so you will need to bind a key, joystick button or similar to trigger it.

<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/9cd5ef84295401ed6c323a6f2d9885882ce1b8db/Images/wikipage/wiki-Rudder-5.png" Width="600">

When the Rudder Brake switch is triggered, a system notification will popup. The pedal position is still set to 50% travel, and pedal sync is stopped. The pedals can now move individually as a brake pedal, with 50% travel. Rudder brake joystick out is reported as Ry-left rudder and Rz-right rudder.

