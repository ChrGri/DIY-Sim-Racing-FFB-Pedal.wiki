# Rudder usage<br>
Enable the Rudder in advanced area.<br>
When enable Rudder, throttle and brake pedal will sync with ESPnow.<br>
And minposition will change according to the pedal position sync.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/9cd5ef84295401ed6c323a6f2d9885882ce1b8db/Images/wikipage/wiki-Rudder-1.png" Width="200"> <br>

# Config setting and limitation<br>
Recommend using the same config for both pedal. it can bind in profiles for easy exchange.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/9cd5ef84295401ed6c323a6f2d9885882ce1b8db/Images/wikipage/wiki-rudder-4.png" Width="600"> <br>
The Linear or Lograrithm force- travel curve is reommmended.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/9cd5ef84295401ed6c323a6f2d9885882ce1b8db/Images/wikipage/wiki-Rudder-2.png" Width="600"> <br>
Rudder default position is in the 50% travel, so make sure the rail travel is enough.<br>
And force - travel will reduce to half. you will feel harder than the full travel.<br>
Recommend control strategy is MPC control.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/9cd5ef84295401ed6c323a6f2d9885882ce1b8db/Images/wikipage/wiki-Rudder-3.png" Width="600"> <br>Only support ESP32S3 Sync output, Rx is used for rudder joystick output.<br>
And if no ESp32S3 ESPSync is found, the jitter will occured.<br>

# Rudder brake
Plugin is built-in an action for exchange the rudder and it's brake mode.<br>
It not in the plugin UI, will need bind a key, joystick or somthing to trigger it.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/9cd5ef84295401ed6c323a6f2d9885882ce1b8db/Images/wikipage/wiki-Rudder-5.png" Width="600"> <br>
when trigger rudder brake, the system beep will popup.<br>
The mechanism is pedal position set to center, and stop sync, but the pedal can move indivisual as a brake pedal with 50% travel.<br>
Rudder brake joystick out is Ry-left rudder and Rz-right rudder.<br>

