# Intro
The ESP reads the load cell each cycle, controlling the pedal position based on the adjusted force–travel curve. Any noise in the loadcell reading will cause unwanted microvibrations in the movement, e.g. grainy pedal feel, shaking pedal. Digital filtering reduces noise but introduces latency, which may cause closed-loop instability and pedal oscillations. A good loadcell reading thus becomes a crucial goal when wanting to achieve a nice behaving pedal. 

Lets start with a bad quality loadcell reading plot like this <br>
![image](https://github.com/user-attachments/assets/6c483ca1-2414-4521-a0a7-aef65af1801f).

This log was taken from the pedal and shows the unfiltered loadcell signal (blue curve), the filtered loadcell reading (red curve) and the servo current (green curve). Until just before 30s, the pedal was left untouched. One can see large spikes in the blue signal, which should not be there. The filtered signal was able to reduce the spikes amplitudes mostly, but definitely fluctuates quite a bit, approximately about 200g of force/weight.


# Stable 5V signal
The external Analog to Digital Converter (ADC) converts the analog loadcell reading into a ESP readable digital signal. The utilized ADS1256 does not measure the loadcell in ratiometric fashion, which makes a noise-free 5V signal crucial for low-noise loadcell readings. Here are some advices for achieving a clean 5V signal.

## Use a good quality USB cable
A significant portion of the provided USB voltage (up to 0.75V according to USB C standard) can be eaten up by the internal resistance of the USB cable. It is recommended to use a good quality USB cable. Please refer to the video from [GreatScott](https://youtu.be/ZikvlsVDiQY?si=NYXuXkUrVr_sr_ea) for more information. 

I only tested a regular 1.2m long USB-C cable and a 0.2m long regular USB-C cable. The 5V signal was probed with an oscilloscope. No significant difference in the 5V bus signal (mean and Vpp) was measured. For the sake of completeness, the oscilloscope plots are depicted below. At the bottom of the plots, the yellow numbers show the mean (e.g. 4.74V) and the voltage fluctuation (e.g. 66.7mVpp). 

Regular 1.2m long cable <br>
![Throttle](https://github.com/user-attachments/assets/6382327b-8442-433e-9d78-dcbfb9ca7ee9)

Regular 0.2m long cable <br> 
![ThrottleButSuperShortUsbCable](https://github.com/user-attachments/assets/89bac33c-e843-4588-96eb-da4735d7575c)

In my setup, USB cable length didn’t significantly impact performance.

## Use an active USB hub
Use a good quality active USB for the pedals. Measurements have shown that using an active USB hub can (a) increase the voltage received by the ESP (4.4V vs 4.7V) and (b) reduce the 5V bus fluctuation. To verify that, the 5V signal received by the ESP was probed via oscilloscope and can be seen below <br>
![ThrottlePowerTransisiton_withText](https://github.com/user-attachments/assets/e48e3521-7c8e-4186-a841-72daede7a777) <br>

The USB hub used in the measurements can be found here [Amazon (affiliate)](https://amzn.to/4jUMJEQ) or [Aliexpress (affiliate)](https://s.click.aliexpress.com/e/_opNYbH6).

The usage of the active USB hub greatly increased the voltage received by the ESP and by that alone increased the excitation voltage of the loadcell.

# Loadcell selection
Lets see what influence the loadcell selection has on the force readings. All loadcells were calibrated to there nominal values in the Simhub plugin. During testing, the loadcells were left untouched and a trace was takes for roughly 10s. After that, a histogram of the loadcell reading is plotted and the empirical standard deviation is calculated from which we can gain knowledge about the signal fluctuation. 

The following plots show the loadcell readings over time/sample on in the left subplots. The right suplots show the histogram of the same data and thus gives a good picture of the noise distribution.

## Cheap loadcell 
Cheap loadcell is used as a synonym for the loadcell referenced in the baseline deign repo. The loadcell deisgn looks like this: <br>
<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/91344ae5-e0e3-4405-8b0e-27dd3453e57c">


### 100kg variant
The 100kg loadcell readings indicate normally distributed force readings. The calculated standard deviation is 8g, see below <br>
![Cheap_100kg](https://github.com/user-attachments/assets/7c0bec1b-b350-4f9b-a864-accbcbd2996f)

### 300kg variant
The 100kg loadcell readings indicate normally distributed force readings. The calculated standard deviation is 20g, see below <br>
![CheapLoadcell_300kg](https://github.com/user-attachments/assets/7aca7aa3-1e57-4e6b-b921-b3cc7dd9907e)



## DYLY-107 (200kg) 
The DYLY-107 design looks like this: <br>
<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/972f1450-8620-467f-8e36-5c8c6defe669">


The 200kg DYLY-107 loadcell readings indicate normally distributed force readings. The calculated standard deviation is 13g, see below <br>
![Dyly107](https://github.com/user-attachments/assets/8fe67573-db2f-4ece-bebf-e9b460d3761a)


## Observations
The DYLY-107 (200kg) reading shows a standard deviation of approx. 13g, whilst the cheaper loadcell (100kg) shows a standard deviation of roughly 8g. 
The measured standard deviation of the cheap 300kg loadcell is 20g. 

## Conclusion
The measured weight noise scales with the loadcell rating (compare cheap 100kg vs. 300kg loadcell traces), which is no supprise. Thus, to reduce force/weight measurement fluctuations, its best to select a loadcell with lower weight rating. Applying weight above the rating, might introduce non-linear beahvior (uncritical for pedal application) or in worst case damage the loadcell. 

Due to the limited number of loadcells, I couldn't judge whether DYLY-107 has a better noise figure than the cheaper loadcells. If we'd interpolate a cheap 200kg loadcells standard deviation from the 100kg and 300kg variants, that'd be (8g+20g) / 2 = 14g. Thats a bit worse than what was estimated from the 200kg DYLY-107 variant. Its up to the user to decide whether 2g of variation is noticable.  
 

# Firmware optimization
## Sample rejection
Remaining voltage spikes can lead to sudden loadcell reading changes, beyond reasonable values. The pedal software contains a simple outlier detection and rejection which greatly helpes suppress these sudden loadcell spikes. The code is depicted below: <br>
![image](https://github.com/user-attachments/assets/8c6ecbd0-99fe-454a-b613-c8c29033bf37)

With the introduction of this outlier detection, the spikes from the uppermost image were easily detected during runtime and improved the pedal response by a lot.

## Kalman filter setting
For additional digital smoothing of the loadcell reading a [Kalman filter](https://en.wikipedia.org/wiki/Kalman_filter) was implemented. It contains dynamic a model to describe the loadcell response. It does not only allow smoothing the loadcell signal, but also estimate hidden states, like force velocity and acceleration, which in turn are used in the damping effect module.

The filter speed can be tunes via the Simhub plugin, see screenshot below <br>
![image](https://github.com/user-attachments/assets/01d5da61-f23a-468a-b0af-4cb8669943e6).

A fast filter response is desirebly to reduce latency and therefore reduce closed loop oscillations. A slow filter setting is desired for good smoothing behavior. Finding a reasonable value is thus a tradeoff and needs to be adjusted by the user.


## Disable Wifi module
Activation of the wifi module on the ESP can cause dynamic load on the 5V signal, significantly influencing the loadcell reading. An example pedal force log can be seen below <br>
![image](https://github.com/user-attachments/assets/7c7751fa-0edb-4b0e-96ee-c4845f6ebeb5).
The blue curve is the unfiltered loadcell reading, the red curve is the filtered loadcell reading. One can see spikes in the filtered loadcell reading all over the trace. Due to limited bandwidth of the serial line, roughly only every 3rd cycle is logged. Thus, some of the spikes in the unfiltered loadcell reading are missing in the plot. 

Probing the 5V signal with an oscilloscope, shows large 5V signal fluctuations of about 190mVpp, see below <br>
![image](https://github.com/user-attachments/assets/936ff614-7d67-49c0-b7de-eba73aaa7aba)

As a workaround, firmwares with disabled ESPnow can now be found in the releases. Unfortunately, this disables rudder or wireless functionality. We are looking to improve the wireless induced fluctuations though.




# Proof of concept
After applying the aforementioned recommendations, its time to test the performance. Previously, it was challenging to achieve smooth pedal response for very soft throttle pedal. Lets change the pedal force to the lowest possible values, a minimum and maximum pedal force (weight) of 0kg and 3kg, see below <br>
![image](https://github.com/user-attachments/assets/06ee353b-05fd-4374-8239-64f1deaa7d67).

Exporting the pedal state logs indicate only small loadcell fluctuations and the pedal feels very smooth, even at fast filter settings. The responsiveness of the pedal is great and its barely possible to make it oscillate, even when applying pressure by hand.

![image](https://github.com/user-attachments/assets/931547c5-5b5b-4107-887c-d748e175c901)

Compared to the uppermost image, the loadcell reading are much nicer and so is the pedal feeling. Less grain and increased closed-loop stability, since better loadcell reading allowed to increase the digital filter dynamic.

# Further hardware optimizations
Despite the good results, reducing the loadcell noise even further is under development. Current research to improve the loadcell readings even further is documented [here](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/AS1256-optimization).
