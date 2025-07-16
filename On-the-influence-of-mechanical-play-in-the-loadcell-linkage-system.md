# Introduction 

In a previous [wiki entry](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Improving-the-loadcell-reading), loadcell reading accuracy and precision have been analyzed. Software and hardware findings have been identified to improve the loadcell reading. In this wiki entry, we'll focus on analyzing the loadcell precision further in dynamic situations, namely when the pedal is beeing pressed. Three topics will be analyzed in detail
1. establish a method to quantify loadcell reading fluctuations in dynamic situations,
2. use the method to analyse the influence of mechanical play in the loadcell linkage system, in particular the upper and lower joints, see below <br>
<img width="400" alt="Bildschirmfoto 2025-07-16 um 09 09 19" src="https://github.com/user-attachments/assets/c136b6c8-41d0-41e3-93c5-f9b60780eab7" />,
3. use the method to analyse the influence of using damping material (TPU) in the loadcell linkage system. 

# 1. Estimating force fluctuations

## In stationary situations (no external force applied to pedal, e.g. pedal not pressed)
In this [wiki entry](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Improving-the-loadcell-reading), only the static loadcell fluctuations have been measured by not touching the pedal, taking multiple loadcell measurements over time and plotting the resulting sample distribution as a histogram, as depicted below <br>
<img width="400" alt="456816390-8fe67573-db2f-4ece-bebf-e9b460d3761a" src="https://github.com/user-attachments/assets/5ab25f62-2a8b-4c81-b25c-708b9e0e0aa7" />.

The left plot shows the raw loadcell measurements over time. The right plot shows the resulting histogram. The noise figure looks normally distributed. The resulting mean and standard deviation is shown in the title of the right hand subplot. The mean gives no valuable information and it's main purpose is to compute the standard deviation. The standard deviation $\sigma$ on the other hand describes the fluctuation of the samples. Assuming normal distribution, ca. 68%, 95% and 99.7% of the samples will be covered by an interval of $\pm \sigma$, $\pm 2\sigma$ and $\pm 3\sigma$, [see](https://en.wikipedia.org/wiki/Standard_deviation). That means, the smaller the computed standard deviation, the smaller the loadcell reading fluctuations. 

Assuming normal distribution, the [mathematical formulas](https://en.wikipedia.org/wiki/Variance) and unbiased estimate of the mean and standard deviation are computed as <br>
$\hat\mu = \frac{1}{N}\sum_{n=1}^N x_k$ and <br>
$\hat\sigma = \sqrt{ \frac{1}{N-1}\sum_{n=1}^N (x_k - \hat\mu)^2 }$, <br>
where $x_k$ is the k-th raw loadcell measurement.


## In dynamic situations (when pedal is pressed)
Estimating the standard deviation in dynamic situations is more challenging, since the mean is not constant anymore, but now changes over time $\mu_k$. To estimate that mean, we take the raw-measurements of the loadcell and apply non-causal, forward-backwards filtering (4th order Butterworth, 30Hz cut-off frequency), see below <br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/5b98fe2a-7a60-4694-a0c4-4da2daba50bc" />. <br>
This [non-causal filter](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/develop/Validation/VisualizePedalLog.ipynb) doesn't induce any lag. The formula is non-trivial anymore, so lets spare it and just call the output $\hat\mu_k$. 

In the static situation, the standard deviation was estimated taking into account all samples. We'll take a smaller portion of the samples by windowing (0.2s was selected as a window). Only the samples within that windows timespan will be taken into account to compute the standard deviation now, see formula below:<br>
$\hat\sigma_k = \sqrt{ \frac{1}{N-1}\sum_{n=k-M/2}^{k+M/2} (x_k - \hat\mu_k)^2 }$.



# 2. Analysis on the influence of mechanical play on loadcell fluctuations 
Lets see how mechanical play in the linkage system can deteriorate the loadcell reading and increase the estimated standard deviation in dynamic situations.

## With mechanical play
The following plot represents a [trace](https://github.com/user-attachments/files/21251213/WithPlay.txt), where the pedal was left untouched at the beginning, then pressed a few times. The raw loadcell measurment is plotted in blue and the non-causal filter mean estimate is plotted in red. Their values are given on the left y-axis. The fluctuations $x_k - \hat\mu_k$ are plotted in purple. The $\hat\sigma_k$ is plotted in orange. Both values are shown in the right hand side y-axis.

<img width="400" alt="newplot (22)" src="https://github.com/user-attachments/assets/fbc1e7da-a0f0-4d7e-8f77-e26777135aa9" />

One can see, that the estimated standard deviation $\hat\sigma_k$ isn't constant over time (orange lines increase in height) and changes significantly when the pedal is beeing activated.





## Reducing mechanical play
### First try
To reduce the play in the linkage system, at first, I tried using a precision 5mm steel shaft. The measurement from the shaft is depicted below <br>
<img width="400" alt="newplot_21" src="https://github.com/user-attachments/assets/302b8e88-a425-4615-8dd6-1eabc8f58860" />.

Although the 608z bearings are rated ABEC-7, there is significant play between the shaft and the bearing, visible by observing the light pass through test <br>
<img width="400" alt="newplot_21" src="https://github.com/user-attachments/assets/59099ac9-29f1-452d-937e-9c259ed751c3" />.

### Second try
As a redneck engineering approach, the M8 threaded rods were wrapped with white teflon tape, until no play was felt anymore, see <br>
<img width="400" alt="newplot (23)" src="https://github.com/user-attachments/assets/f29252b8-8fb1-46cb-a5c0-afa058e65752" /> <br>
<img width="400" alt="newplot (23)" src="https://github.com/user-attachments/assets/284c35a5-1902-4efb-98aa-0af422adf138" />.


### Observation  
A similar [trace](https://github.com/user-attachments/files/21252494/DiyFfbPedalStateLog_2.txt) was captured and the data was processed. The resulting graph can be seen below <br>
<img width="400" alt="newplot (24)" src="https://github.com/user-attachments/assets/c94eec41-0461-444b-b457-2faeea2ac9d5" />.

It can be seen, that the $\hat\sigma_k$ still increases, when the pedal moves. No meaningful difference was observed. 





# 3. Analysis on the influence of damping material on loadcell fluctuations

Images taken from the CAD software of the adapted parts can be seen below: <br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/f662728c-0261-4d44-a838-bca49b68c2e6" /> <br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/2a539a63-0fb4-4a17-a148-359bb0d64728" />.


<img width="400" alt="newplot_21" src="https://github.com/user-attachments/assets/0783f543-f889-4115-9f70-7db6e441cc68" />. <br>


much more even now and doesn't show the large increases, when pedal is moving anymore. Subjectively, closed-loop stability was improved a lot since pedal oscillations were harder to trigger.


# Conclusion
In the precious section, the influence of mechanical play in the loadcell linkage has been analyzed. It was shown how to estimate loadcell fluctuations in dynamic situations. Traces from pedal with and without mechanical play in the linkage system have been recorded and it was shown, that loadcell fluctuation can increase during pedal movement, when theres significant play in the linkage system. By reducing the mechanical play in the system, the fluctuations have been greatly reduced, potentially improving the closed-loop behavior of the pedal and reducing the risk of pedal oscillations.










# Hypothesis testing
Since the cause of the large fluctuations was not clear, multiple tests were done to check whether its EMI or mechanically caused. It was tested, whether the fluctuation changes, when
1. the PCB was placed at a larger distance from the servo motor
2. the 36V power bus is removed from the PCB and the servo is fed from the PSU instead 
3. moving the loadcell location more away from the servo
4. unhinging the loadcell arm from the pedal arm and applying force to the loadcell arm directly.

Since hypothesis 1. to 3. didn't show any improvements in the data, we'll skip showing them here. What made a meaningfull difference though, was hypothesis 4. From that the conclusion was made, that the larger force fluctuations might be caused by play in the pedal arm and/or accelerartion/jerk spikes applied on the loadell. To mitigate them, the loadcell connection arms, marked in the following image in red, have been 3d printed from soft TPU for testing. <br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/b82daaba-09ad-4cb3-a934-8c12b1e2cb62" />



With that change, a similar force trace looks like that <br>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/37b49225-88eb-4e02-a365-f299c9fe258d" />.

One can see a significant reduction in the estimated loadcell fluctuation. The pedal feel can be described as noticeably smoother. I haven't felt any added cushion when pressing the pedal compared to the metal/hard plastic adapters. From that standpoint, the TPU adapters could have been made softer for the testing. What hasn't been checked so far is the longlife resiliance of the TPU parts. This is an ongoing topic.

















