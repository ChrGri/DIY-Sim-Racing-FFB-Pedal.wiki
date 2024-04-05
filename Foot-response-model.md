Describe the response model of the foot here.

# Response identification
A routine was written, which let the pedal move towards and away from the foot in steps. When resting the foot on the pedal, this can be used to measure the step response of the force and eventually allows to identify the foot model. Below, you can see an example of this step response. <br>
![image](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/49daffe2-1518-4737-8c9a-a470c2ed6acc)

The lower graph shows the pedal position over time. The upper graph the measured force from the loadcell.
One can clearly see the oscillating response of the force, which indicates a time depended behaviour. In technical terms, this indicates a model of greater than 1st order.