# Introduction 

In a previous [wiki entry](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Improving-the-loadcell-reading), loadcell reading accuracy and precision have been analyzed. Software and hardware findings have been identified to improve the loadcell reading. In this wiki entry, we'll focus on analyzing the influence of mechanical play in the loadcell linkage system, in particular the upper and lower joints, see below <br>
<img width="400" alt="Bildschirmfoto 2025-07-16 um 09 09 19" src="https://github.com/user-attachments/assets/c136b6c8-41d0-41e3-93c5-f9b60780eab7" />.


# Estimating the force mean in dynamic situations
In this [wiki entry](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Improving-the-loadcell-reading), only the static loadcell fluctuations have been measured by not touching the pedal, taking multiple loadcell measurements over time and plotting the resulting sample distribution as a histogram. The noise figure looked normally distributed for most cases and the standard deviation was computed to rank the different configurations. 

In this part, we'll focus on estimating the fluctuation, even when the pedal is not stationary and hence moving. To compute the fluctuation, we'll need the forces mean value, which depends on time, when pedal is moving. To estimate that mean, we take the raw-measurements of the loadcell and apply non-causal, forward-backwards filtering (4th order Butterworth, 30Hz cut-off frequency), see below <br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/5b98fe2a-7a60-4694-a0c4-4da2daba50bc" />. <br>
This [non-causal filter](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/develop/Validation/VisualizePedalLog.ipynb) doesn't induce any lag. The difference of the raw loadcell reading to this dynamic moving mean value, thus gives an estimate of the instantaneous fluctuation. An example is depicted below, where the difference is plotted in purple. One can see larger fluctuations at times, where the force is high (blue, red and green line) and lower fluctuations, when the force itself is low. <br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/2b41f32a-11d2-4ea9-b9fb-6132d1d29418" />

# Hypothesis testing
Since the cause of the large fluctuations was not clear, multiple tests were done to check whether its EMI or mechanically caused. It was tested, whether the fluctuation changes, when
1. the PCB was placed at a larger distance from the servo motor
2. the 36V power bus is removed from the PCB and the servo is fed from the PSU instead 
3. moving the loadcell location more away from the servo
4. unhinging the loadcell arm from the pedal arm and applying force to the loadcell arm directly.

Since hypothesis 1. to 3. didn't show any improvements in the data, we'll skip showing them here. What made a meaningfull difference though, was hypothesis 4. From that the conclusion was made, that the larger force fluctuations might be caused by play in the pedal arm and/or accelerartion/jerk spikes applied on the loadell. To mitigate them, the loadcell connection arms, marked in the following image in red, have been 3d printed from soft TPU for testing. <br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/b82daaba-09ad-4cb3-a934-8c12b1e2cb62" />

Images taken from the CAD software of the adapted parts can be seen below: <br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/f662728c-0261-4d44-a838-bca49b68c2e6" /> <br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/2a539a63-0fb4-4a17-a148-359bb0d64728" />.


With that change, a similar force trace looks like that <br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/37b49225-88eb-4e02-a365-f299c9fe258d" />.

One can see a significant reduction in the estimated loadcell fluctuation. The pedal feel can be described as noticeably smoother. I haven't felt any added cushion when pressing the pedal compared to the metal/hard plastic adapters. From that standpoint, the TPU adapters could have been made softer for the testing. What hasn't been checked so far is the longlife resiliance of the TPU parts. This is an ongoing topic.

















