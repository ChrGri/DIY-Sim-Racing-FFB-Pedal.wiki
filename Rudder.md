# Rudder usage<br>
Enable the Rudder in advanced area.<br>
When enable Rudder, throttle and brake pedal will sync with ESPnow.<br>
And minposition will change according to the pedal position sync.<br>

(rudder-1)

# Config setting and limitation<br>
Recommend using the same config for both pedal. it can bind in profiles for easy exchange.<br>
(rudder-4)
The Linear or Lograrithm force- travel curve is reommmended.<br>
(rudder-2)
Rudder default position is in the 50% travel, so make sure the rail travel is enough.<br>
And force - travel will reduce to half. you will feel harder than the full travel.<br>
Recommend control strategy is MPC control.
(rudder-3)
Only support ESP32S3 Sync output, Rx is used for rudder joystick output.<br>
And if no ESp32S3 ESPSync is found, the jitter will occured.<br>

# Rudder brake
Plugin is built-in an action for exchange the rudder and it's brake mode.<br>
It not in the plugin UI, will need bind a key, joystick or somthing to trigger it.<br>
(rudder-5)
when trigger rudder brake, the system beep will popup.<br>
The mechanism is pedal position set to center, and stop sync, but the pedal can move indivisual as a brake pedal with 50% travel.<br>
Rudder brake joystick out is Ry-left rudder and Rz-right rudder.<br>

