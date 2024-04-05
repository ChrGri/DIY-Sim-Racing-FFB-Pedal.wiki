
# PID

# MPC
The model predictive control (MPC) strategy  uses a model of the foot to estimate the sled movement which would minimize future force-position deviations from the configured force-position graph.

Lets assume the pedal is at position $p_0$ which is known by the loadcell reading and the servo position. The position is depicted in the following force-vs-travel diagram, which is configured via the Simhub plugin:<br>
<img width="509" alt="image" src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/8a83af25-46ee-4dab-ac7a-291641279897">

Where $f$ is force and $x$ is travel. Based on the current travel position we can measure the force error $f_e$. The blue line depicts the foot model, from which we now, that moving the pedal closer to the foot will increase the loadcell reading, moving away will decrease the loadcell reading. Moving the pedal, changes the target force, as the position in the force-travel curve changes. 

Now, a new target point $p_1$ is searched, which would minimize upcoming $f_e$. The point is numerically found via [Newton algorithm](https://en.wikipedia.org/wiki/Newton%27s_method). It uses the gradient of the force-travel curve $\frac{\partial f}{\partial x}$ and the slope of the foot model $\frac{\partial f_\text{foot}}{\partial x}$ to find their intersection recursively. 

## Here is an example of a Newton solver iteration:

The force error is defined as:<br>
$f_e = -k_1 * x_0 + b - forceCurve(x)$

The new position is $x_1$ is found by:<br>  
$x_1 = x_0 - \frac{ f_e }{ f'_e }$

The linearized force error $f'_e$ is defined as follows:<br>
$f'_e = \frac{\partial f_e }{ \partial x } = -k_1 -  \frac{\partial f}{\partial x} $



