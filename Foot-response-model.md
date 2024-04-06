# General LTI description
The simplest model is, when the output of the model doesn't depend on time. A linear time-invariant [LTI](https://en.wikipedia.org/wiki/Linear_time-invariant_system) can be described like such:<br>
$\lambda_2 \frac{d^2 f_\text{foot}(t)}{d t^2} + \lambda_1 \frac{d f_\text{foot}(t)}{d t} + \lambda_0 f_\text{foot}(t) = b(t)$

Alternative literature can be found [here](https://www.daslhub.org/unlv/courses/00coursesUsb/labviewCourseDevelopment/labview-06-DampedCompoundPendulum/2nd%20order04.pdf).

The $\lambda$ are time-invariant model parameters. $f_\text{foot}$ is the force response of the foot to the system input $u(t)$. In our case, the system input $u(t)$ is the sled position $x(t)$. $\frac{d^n f_\text{foot}(t)}{d t^n}$ are the $n$-th order time derivatives. 

In this particular case, a 2nd order system was shown, since it includes a 2nd order derivative.



# 0th order LTI
If we model the foot to behave like a perfect spring. The reactive force increases as the pedal moves towards the foot and decreases when the pedal moves away from the foot. The force doesn't change with derivatives of the position change, e.g. velocity and acceleration,<br>
$\lambda_0 f_\text{foot}(t) = b(t) = x(t)$<br>
=> $f_\text{foot}(t) = \frac{x(t)}{\lambda_0}$


Via 
[total-differential](https://de.wikipedia.org/wiki/Totales_Differential), the foot is modeled like such:<br>
$\Delta f = f_\text{foot}(t_2) - f_\text{foot}(t_1) =
\frac{x(t_2)}{\lambda_0} - \frac{x(t_1)}{\lambda_0} =
\frac{\partial f_\text{foot}}{\partial x} \Delta x 
= -k_1 \Delta x$

The slope $\frac{\partial f_\text{foot}}{\partial x}$ defines the stiffness of the foot and has the unit kg per mm. Positive $x$ means moving away from the foot.


# 1st order LTI
In contrast to the 0th order system, the response also depends on change of velocity.

$\Delta f = -k_1 \Delta x + \mu \Delta v $

# 2nd order LTI
In contrast to the 0th order system, the response also depends on change of velocity $v$ and acceleration $a$.

$\Delta f = -k_1 \Delta x + \mu \Delta v + \lambda \Delta a $




# Response identification
A routine was written, which let the pedal move towards and away from the foot in steps. When resting the foot on the pedal, this can be used to measure the step response of the force and eventually allows to identify the foot model. Below, you can see an example of this step response. <br>
![image](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/49daffe2-1518-4737-8c9a-a470c2ed6acc)

The lower graph shows the pedal position over time. The upper graph the measured force from the loadcell.
One can clearly see the oscillating response of the force, which indicates a time depended behaviour. In technical terms, this indicates a model of greater than 1st order.