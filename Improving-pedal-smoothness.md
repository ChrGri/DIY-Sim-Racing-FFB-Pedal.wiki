# Introduction 

In a previous [wiki entry](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Improving-the-loadcell-reading), loadcell reading accuracy and precision have been analyzed. Software and hardware findings have been identified to improve the loadcell reading. In this wiki entry, we'll focus on improving the pedal smoothness or graininess, which describes the non-smooth feeling by pressing the pedal. It can have various causes, e.g. non-smooth rails, BLDC motor cogging, closed-loop noise, electro-magnetic-interference.



# Estimating the force mean in dynamic situations
In this [wiki entry](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Improving-the-loadcell-reading), only the static loadcell fluctuations have been measured by not touching the pedal, taking multiple loadcell measurements over time and plotting the resulting sample distribution as a histogram. The noise figure looked normally distributed for most cases and the standard deviation was computed to rank the different configurations. 

In this part, we'll focus on estimating the fluctuation, even when the pedal is not stationary and hence moving. To compute the fluctuation, we'll need the forces mean value, which depends on time, when pedal is moving. To estimate that mean, we take the raw-measurements of the loadcell and apply non-causal, forward-backwards filtering (Butterworth, 50Hz corner frequency). This non-causal filter doesn't induce any lag. 








