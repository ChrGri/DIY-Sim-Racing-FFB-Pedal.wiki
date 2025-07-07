# Intro
The ESP reads the loadcell each cycle, controlling the pedal position based on the adjusted force–travel curve. Any noise in the loadcell reading will cause unwanted micro-vibrations in the movement, e.g., a grainy pedal feel or a shaking pedal. Digital filtering reduces noise but introduces latency, which may cause closed-loop instability and pedal oscillations. A good loadcell reading thus becomes a crucial goal when aiming to achieve a nicely behaving pedal. 

Let's start with a bad-quality loadcell reading plot like this <br>
![image](https://github.com/user-attachments/assets/6c483ca1-2414-4521-a0a7-aef65af1801f).

This log was taken from the pedal and shows the unfiltered loadcell signal (blue curve), the filtered loadcell reading (red curve), and the servo current (green curve). Until just before 30s, the pedal was left untouched. One can see large spikes in the blue signal, which should not be there. The filtered signal was able to reduce the spikes amplitudes mostly but fluctuated quite a bit, approximately about 200g of force/weight.

All the subsequent tests were done with V5 PCB.






# Stable 5V signal
The external Analog to an analog-to-digital converter (ADC) converts the analog loadcell reading into an ESP-readable digital signal. The utilized ADS1256 does not measure the loadcell in a ratiometric fashion, which makes a noise-free 5V signal crucial for low-noise loadcell readings. Here is some advice for achieving a clean 5V signal.

## Use a good quality USB cable
A significant portion of the provided USB voltage (up to 0.75V according to USB C standard) can be eaten up by the internal resistance of the USB cable. It is recommended to use a good-quality USB cable. Please refer to the video from [GreatScott](https://youtu.be/ZikvlsVDiQY?si=NYXuXkUrVr_sr_ea) for more information. 

I only tested a regular 1.2m long USB-C cable and a 0.2m long regular USB-C cable. The 5V signal was probed with an oscilloscope. The measurements are depicted below. The line is the channel of interest. <br>

| cable variant | measurements plots | identified values |
| ------------- | ------------- | ------------- | 
| 1.2m regular cable | <img width="500" alt="Wiring" src="https://github.com/user-attachments/assets/6382327b-8442-433e-9d78-dcbfb9ca7ee9"> |  approx. 4.73 Vrms and 65mVpp |
|0.2m regular cable | <img width="500" alt="Wiring" src="https://github.com/user-attachments/assets/89bac33c-e843-4588-96eb-da4735d7575c"> | approx. 4.74 Vrms and 67mVpp|

The Vrms and Vpp values looked very close, indicating no significant difference by the used USB cable in my setup.




## Use an active USB hub
Use a good-quality active USB for the pedals. Measurements have shown that using an active USB hub can (a) increase the voltage received by the ESP (4.4V vs 4.7V) and (b) reduce the 5V bus fluctuation. To verify that the 5V signal received by the ESP was probed via oscilloscope and can be seen below <br>
![ThrottlePowerTransisiton_withText](https://github.com/user-attachments/assets/e48e3521-7c8e-4186-a841-72daede7a777) <br>

The USB hub used in the measurements can be found here [Amazon (affiliate)](https://amzn.to/4jUMJEQ) or [Aliexpress (affiliate)](https://s.click.aliexpress.com/e/_opNYbH6).

The usage of the active USB hub greatly increased the voltage received by the ESP and by that alone increased the excitation voltage of the loadcell.






# Loadcell selection
Let's see what influence the loadcell selection has on the force readings. I had three different loadcell variants available
1. YZC-516C loadcell design, referenced in the baseline design in  100kg rating
2. YZC-516C loadcell design, referenced in the baseline design in 300kg rating
3. A smaller and more expensive DYLY-107, also referenced in the baseline repo, in 200kg rating.

All loadcells were calibrated to their nominal rating in the Simhub plugin. During testing, the loadcells were left untouched and a trace was taken for approximately 10s. After that, a histogram of the loadcell reading is plotted and the empirical standard deviation is calculated from which we can gain knowledge about the signal fluctuation. 

The following plots show the loadcell readings over time/sample in the left subplots. The right subplots show the histogram of the same data and thus give a good picture of the noise distribution.

| info | YZC-516C | DYLY-107 | 
| ------------- | ------------- | ------------- |
|Design | <img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/91344ae5-e0e3-4405-8b0e-27dd3453e57c">| <img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/972f1450-8620-467f-8e36-5c8c6defe669"> |
|100kg variant measurments| <img width="500" alt="Wiring" src="https://github.com/user-attachments/assets/7c0bec1b-b350-4f9b-a864-accbcbd2996f"> | not available |
|200kg variant measurments| not available|  <img width="500" alt="Wiring" src="https://github.com/user-attachments/assets/8fe67573-db2f-4ece-bebf-e9b460d3761a"> |
|300kg variant measurments|  <img width="500" alt="Wiring" src="https://github.com/user-attachments/assets/7aca7aa3-1e57-4e6b-b921-b3cc7dd9907e"> | not available |


## Observations
The DYLY-107 (200kg) reading shows a standard deviation of approx. 13g, whilst the YZC-516C loadcell (100kg) shows a standard deviation of roughly 8g for the 100kg rating variant and 20g for the 300kg variant. All histograms show normal distributed behavior.

## Conclusion
The measured weight noise scales with the loadcell rating (compare cheap 100kg vs. 300kg loadcell traces), which is no surprise. Thus, to reduce force/weight measurement fluctuations, it's best to select a loadcell with a lower weight rating. Applying weight above the rating might introduce non-linear behavior (uncritical for pedal application) or in the worst case damage the loadcell. 

Due to the limited number of loadcells, I couldn't judge whether DYLY-107 has a better noise figure than the YZC-516C loadcells. If we'd interpolate a YZC-516C 200kg loadcells standard deviation from the 100kg and 300kg variants, that'd be (8g+20g) / 2 = 14g. That'd be 1g worse than what was estimated for the 200kg DYLY-107 variant. It's up to the user to decide whether this increase would be noticeable. 






 

# Firmware optimization
## Sample rejection
Remaining voltage spikes can lead to sudden loadcell reading changes, beyond reasonable values. The pedal software contains a simple outlier detection and rejection which greatly helps suppress these sudden loadcell spikes. The code is depicted below: <br>
![image](https://github.com/user-attachments/assets/8c6ecbd0-99fe-454a-b613-c8c29033bf37)

With the introduction of this outlier detection, the spikes from the uppermost image were easily detected during runtime and improved the pedal response by a lot. The change has been integrated into the official software an requires no user action.

## Kalman filter setting
For additional digital smoothing of the loadcell reading, a [Kalman filter](https://en.wikipedia.org/wiki/Kalman_filter) was implemented. It contains dynamic a model to describe the loadcell response. It does not only allow smoothing of the loadcell signal but also estimates hidden states, like force-velocity and acceleration, which in turn are used in the damping effect module.

The filter speed can be tuned via the Simhub plugin, see the screenshot below <br>
![image](https://github.com/user-attachments/assets/01d5da61-f23a-468a-b0af-4cb8669943e6).

A fast filter response is desirable to reduce latency and therefore reduce closed-loop oscillations. A slow filter setting is desired for good smoothing behavior. Finding a reasonable value is thus a tradeoff and needs to be adjusted by the user.


## Disable Wifi module
Activation of the wifi module on the ESP can cause dynamic load on the 5V signal, significantly influencing the loadcell reading. An example pedal force log can be seen below <br>
![image](https://github.com/user-attachments/assets/7c7751fa-0edb-4b0e-96ee-c4845f6ebeb5).
The blue curve is the unfiltered loadcell reading, and the red curve is the filtered loadcell reading. One can see spikes in the filtered loadcell reading all over the trace. Due to the limited bandwidth of the serial line, roughly only every 3rd cycle is logged. Thus, some of the spikes in the unfiltered loadcell reading are missing in the plot. 

Probing the 5V signal with an oscilloscope, shows large 5V signal fluctuations of about 190mVpp, see below <br>
![image](https://github.com/user-attachments/assets/936ff614-7d67-49c0-b7de-eba73aaa7aba)

As a workaround, firmware with disabled ESPnow can now be found in the releases. Unfortunately, this disables the rudder or wireless functionality. We are looking to improve the wireless-induced fluctuations though.




# Proof of concept
After applying the aforementioned recommendations, it's time to test the performance. Previously, it was challenging to achieve a smooth pedal response for a very soft throttle pedal. Let's change the pedal force to the lowest possible values, a minimum and maximum pedal force (weight) of 0kg and 3kg, see below <br>
![image](https://github.com/user-attachments/assets/06ee353b-05fd-4374-8239-64f1deaa7d67).

Exporting the pedal state logs indicates only small loadcell fluctuations and the pedal feels very smooth, even at fast filter settings. The responsiveness of the pedal is great and it's barely possible to make it oscillate, even when applying pressure by hand.

![image](https://github.com/user-attachments/assets/931547c5-5b5b-4107-887c-d748e175c901)

Compared to the uppermost image, the loadcell reading is much nicer and so is the pedal feeling. Less grain and increased closed-loop stability, since better loadcell reading allowed to increase in the digital filter dynamic.

# Further hardware optimizations

## Ratiometric measurement 
Ratiometric measurement is beneficial when the excitation voltage of the loadcell is noisy. By referencing the ADC's measurements to the same supply or reference voltage that powers the loadcell, any fluctuations or noise present on that supply affect both the input signal and the reference equally. As a result, the ratio remains stable, improving measurement accuracy and stability, especially in environments with noisy or unstable power.

On V5 PCB, the loadcell excitation comes from the ESPs 5V bus. By soldering the loadcells excitation to the ADSs devboards reference voltage source (outport of the OPA350), as shown in the picture below, ratiometric measurement can be achieved.  <br>
<img width="500" alt="0508 ADS1256_2" src="https://github.com/user-attachments/assets/6aa5da87-675d-4496-b47d-4c849f15af61" /> <br>
Connecting the loadcell in between the operation amplifier and R2 reduces current flow through R2, which would cause an unwanted voltage drop of the reference voltage for the ADS1256 chip. 

In practice it looks like this: <br>
<img width="500" alt="0508 ADS1256_2" src="https://github.com/user-attachments/assets/bd10933d-d81a-4e9f-83f0-d8a1c2388d3d" />.

### Measurments
During testing, I found that my two ADS1256 dev boards seemed to be of different quality, as their load cell reading quality significantly differed. I have included measurements for both ADS boards below. For testing, I left the loadcell/pedal untouched while collecting pedal logs of roughly 1kB filesize. The trace log was repeated 5 times for each configuration for statistical reasons. To handle the excitation voltage change, the nominal loadcell rating setting in the Simhub plugin was adjusted from 200kg to 400kg, when using 2.5V to excite the loadcell.

| Sample |good ADS 5V excitation | good ADS 2.5V excitation | bad ADS 5V excitation | bad ADS 2.5V excitation |
| -------------| ------------- | ------------- | ------------- | ------------- |
|1|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/76555da7-a556-428d-bcb7-906f5a2a2143">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/8f314e58-d447-47d1-ad81-e30c3586c779">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/6041ea32-6853-4976-bc96-740fa74052a6">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/0822a7cb-340b-4db5-a9f7-699a05fe7a9f">|
|2|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/988f8d0d-a66f-403d-a178-6be5c3fcccd9">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/c5cc0c1c-800b-4433-ae7b-d1df1667e79c">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/4cd7117c-1b7e-48ed-ac6f-18aa506b7f9c">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/9f658207-31a8-4aa5-99ea-5c38b57d6d80">|
|3|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/a9bf590c-f68a-44e7-b4b0-56cc34204d5b">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/7c0e3d60-d4bb-43d8-9504-a31897f4f0cd">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/5f057ef3-5f0b-4f10-973c-10d5b360c7c2">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/e4cd1707-1d57-47c4-9383-6565cbdc03ce">|
|4|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/c02c91b7-b373-4ee9-84b9-d8746a33d6d7">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/f098482b-3870-4a07-8c9d-463e803127f2">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/470d7779-6d77-404d-824a-6ab58cc9a660">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/7807f18a-31de-4b5a-8369-0ddb06c01bbc">|
|5|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/a6e9a15a-49a5-40c1-8ce3-29efa724aae3">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/96be1a3a-90be-4752-873f-960b4cad9455">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/2ba3385e-ddbb-40d2-a47d-5a396aa7b79e">|<img width="200" alt="Wiring" src="https://github.com/user-attachments/assets/a60eec7d-8774-4bb8-a59b-e60c50e0bb60">|

### Observations
For the good ADS1256, the standard deviation for 5V excitation typically was around 10-11g. For 2.5V it was around 20g. 

For the bad ADS1256, the standard deviation for 5V excitation typically was around 62g, and in the last measurement >90g. For the 2.5V excitation, it was typically around 20g. 

Also, the force reading from the 5V bad ADS plots shows some slower process fluctuations, making the reading fluctate between 0kg and 0.7kg, whereas all other measurements typically fluctuate between 0kg and 0.1kg.

### Conclusion
For the bad ADS1256, switching from 5V excitation to 2.5V doubled the identified standard deviation, which is as expected. 
The bad ADS1256 had strong fluctuating measurements at 5V, resulting in a standard deviation >4 times larger compared to the good ADS. After switching to a 2.5V reference voltage source, the standard deviation decreased to 20g. The results follow the theory and thus prove a more consistent measurement when using a ratiometric measurement setup.  

# ADS1220
Available ADS1220 dev boards have the advantage, that they expose the reference signal. This allows easy integration of ratiometric measurement setups. With the DYLY-107 200kg loadcell following noise figure was observed <br>: 
![newplot (3)](https://github.com/user-attachments/assets/4ea8cd9c-8f09-4e79-ada9-d290d6b41109)

It looks to be on par with the ADS1256.




# ADS1256, buffer vs. no buffer

![image](https://github.com/user-attachments/assets/63d3a8ba-7480-4f4a-8712-efa37a430cfb)


no buffer: <br>
![newplot (2)](https://github.com/user-attachments/assets/b7923f40-620d-4f6d-a5cb-2806bcec9444)
with buffer: <br>
![newplot (4)](https://github.com/user-attachments/assets/f9761159-0b84-470d-bb9e-c1522b5c77c7)




# Connecting the loadcell shield
To check the influence of connecting the loadcell shield to ground, additional tests were done. Results to follow.

# Research

Despite the good results, reducing the loadcell noise even further is under development. Current research to improve the loadcell readings even further is documented [here](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/AS1256-optimization).