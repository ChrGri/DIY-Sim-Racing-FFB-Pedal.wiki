# Effects<br>
Almost effects is trigger by simhub, so make sure the usb data connection from PC to esp32 is good.<br>
The effects can be enable or disable by a simhub dashboard overlay or simhub actions binding.<br>
## ABS/TC effects<br>
https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/3ac9024e7d32a62698c71cf2454378a7e686233c/Images/wikipage/Wiki-effects-ABS.png
ABS effect is trigger by telemetry dats through Simhub, some sims didnt provide the data(like WRC, DirtRally or GT series), the effects will not be triggered on those sims, alternative way was Wheelslip effect or simulated ABS effect.<br>
TC effect is only can be trigger by telemetry data through Simhub, no alternative way for now.<br>
[![Demo](https://img.youtube.com/vi/iFKZ5H8Gryo/0.jpg)](https://www.youtube.com/watch?v=iFKZ5H8Gryo)<br>
The Abs effect can be observed started from 5s.<br>
The effect Amplifide value was recommend set 5% of the force range.<br>
### Simulated ABS<br>
This option is for those sims didnt support ABS telemetry data output and didnt didnt support wheelslip calculation.<br>
After enable the option, the red slider in Force-Travel curve will appear, the trigger value can be set via the slider.<br>
Min value is 50%, Max value is 95% of total force output.<br>
After enable the option, send config to pedal is needed, the simulated ABS effect calculated by ESP32, not simhub.<br>
## Engine RPM/Speed Rumble effect
## Bite Point
## G force effect
## WheelSlip notification
## Road Impact effect