# Todo
1. Add osciloscope measurements 
- with ESPnow
- without ESPnow
- With active USBhub
2. Add recommended USB hub
3. Upload proof of concept results
4. Compare different loadcells 

# Intro
The ESP reads the loadcell every cycle and controls the pedal position according to the adjusted force-travel curve settings. Any noise in the loadcell reading will cause unwanted microvibrations in the movement, e.g. grainy pedal feel, shaking pedal. Digital filtering can be (and is) applied to reduce the noise, however, it will introduce unwanted latency, which can cause closed loop instability and thus pedal oscillations. Good loadcell rading thus becomes a crucial goal when wanting to achieve a nice behaving pedal. 

# Stable 5V signal
The external Analog to Digital Converter (ADC) converts the analog loadcell reading into a ESP readable digital signal. 

## Good USB cable
A significant portion of the provided USB voltage can (up to 0.75V according to USB C standard) be eaten up by the internal resistance of the USB cable. It is recommended to use a good quality USB cable. Please refer to the video from [GreatScott](https://youtu.be/ZikvlsVDiQY?si=NYXuXkUrVr_sr_ea) for more information.

## Active USB hub
Use an good quality active USB for the pedals. Measurments have shown that using an active USB hub can (a) increase the voltage received by the ESP (4.5V vs 4.7V) and (b) reduce the 5V bus fluctuation. Especially the bus fluctuation has significant impact on the loadcell reading noise and is diretly proportional to it.

## Smoothing 5V signal with added capacitance
To achieve even smoother 5V signal and thus improve loadcell reading noise, it might be benefitial to add a small capacitor in the 5V line close to the loadcell. 


# Loadcell selection
Lets see what influence the loadcell selection has on the force readings.

## Cheap loadcell 
### 100kg variant
### 200kg variant
### 300kg variant

## DYLY-107
 


# Firmware optimization
## Sample rejection
Remaining voltage spikes can lead to sudded loadcell reading chnages, beyond reasonable values. The pedal software contains a simple outlier detection and rejection which greatly helpes suppress these sudden loadcell spikes. The code is depicted below: <br>
![image](https://github.com/user-attachments/assets/8c6ecbd0-99fe-454a-b613-c8c29033bf37)


## Kalman filter setting
For additional digital smoothing of the loadcell reading a [Kalman filter](https://en.wikipedia.org/wiki/Kalman_filter) was implemented. It contains dynamic a model to describe the loadcell response. It does not only allow smoothing the loadcell signal, but also estimate hidden states, like force velocity and acceleration, which in turn are used in the damping effect module.

The filter speed can be tunes via the Simhub plugin. A fast filter response is desirebly to reduce latency and therefore reduce closed loop oscillations. A slow filter setting is desired for good smoothing behavior. Finding a reasonable tuning value is thus a tradeoff and needs to be adjusted by the user.


## Disable Wifi module
Activation of the wifi module on the ESP can cause dynamic load on the 5V signal, significantly influencing the loadcell reading. 




# Proof of concept
After applying the aforementioned recommendations, its time to test the performance. Previously, it was challanging to achieve smooth pedal response for very soft throttle pedal. Lets change the pedal force to the lowest possible values, a minimum and maximum pedal force (weight) of 0kg and 3kg. 

Exporting the pedal state logs indicate only small loadcell fluctuations and the pedal feels very smooth, even at fast filter settings. The responsiveness of the pedal is great and its barely possible to make it oscillate, even when applying pressure by hand.


# Further hardware optimizations
Despite the good results, reducing the loadcell noise even further is under development. Current research to improve the loadcell readings even further is documented [here](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/AS1256-optimization).
