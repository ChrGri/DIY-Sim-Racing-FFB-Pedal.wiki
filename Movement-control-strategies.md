
# PID
The PID strategy measures the instantaneous deviation $f_e$ and computes a time dependent movement based on the PID parameters. 
The movement correction depends on the $P$, $I$ and $D$ gain.

Whereas <br>
k_p: is proportional gain -> $u_k(t) = k_p f_e(t)$ <br>
k_i: is integral gain -> $u_i(t) = \int_{t=0}^T k_i f_e(t) dt$<br>
k_d: is derivative gain -> $u_d(t) = k_d \frac{\partial f_e(t)}{\partial t}$ <br>

The controller output is the sum of the individual terms <br>
$u(t) = u_k(t) + u_i(t) + u_d(t)$


# MPC
The model predictive control (MPC) strategy  uses a model of the foot to estimate the sled movement which would minimize future force-position deviations from the configured force-position graph. Currently the system is modeled as a 0th order system, which means that the model reacts instantly and has no response time. This assumption reduces the computational complexity and the tuning effort a lot. Even though this assumption is pretty rough, the pedal response feels already pretty good. It's planned to consider time depended behavior in the future.  

Lets assume the pedal is at position $p_0$ which is known by the loadcell reading and the servo position. The position is depicted in the following force-vs-travel diagram, which is configured via the Simhub plugin:<br>
<img width="509" alt="image" src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/3fc328fe-025d-4983-9c6e-6380e1345a98">

Where $f$ is force and $x$ is travel. The desired force-travel behavior is depicted as $g(x)$. Based on the current travel position we can measure the force error $f_e$ as the vertical distance to $g(x)$. 

The blue line depicts the foot model. Moving the pedal closer to the foot will increase the loadcell reading, moving away will decrease the loadcell reading. However, moving the pedal itself changes the target force, as the position $x$ in the force-travel curve changes. 

Now, a new target point $p_1$ is searched, which would minimize upcoming $f_e$. The point is numerically found via [Newton algorithm](https://en.wikipedia.org/wiki/Newton%27s_method). It uses the gradient of the force-travel curve $\frac{\partial g(x)}{\partial x}$ and the slope of the foot model $\frac{\partial f_\text{foot}}{\partial x}$ to find their intersection recursively. 

## Foot model
The reactive force of the foot is modeled as a line in the force-travel diagram. The reactive force increases as the pedal moves towards the foot and decreases when the pedal moves away from the foot. The slope $\frac{\partial f_\text{foot}}{\partial x}$ defines the stiffness of the foot and has the unit kg per mm. Positive $x$ means moving away from the foot.

The foot is modeled like such:<br>
$\Delta f = \frac{\partial f_\text{foot}}{\partial x} \Delta x = -k_1 \Delta x$

## Here is an example of a Newton solver iteration:

The force error is defined as:<br>
$f_e(x_0) = -k_1 x_0 + b - g(x_0)$

$b$ is the intersection of the foot model line with the y-axis. $x_0$ is the current sled position.

The new sled position $x_1$ is found by:<br>  
$x_1 = x_0 - \frac{ f_e(x_0) }{ f'_e(x_0) }$

The linearized force error $f'_e$ is defined as follows:<br>
$f'_e(x_0) = \frac{\partial f_e(x_0) }{ \partial x } = -k_1 -  \frac{\partial g(x_0)}{\partial x}$

For each cycle, the Newton-solver iteration is repeated multiple times.





