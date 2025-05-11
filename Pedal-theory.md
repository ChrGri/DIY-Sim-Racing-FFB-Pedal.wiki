# Foot response model

## General LTI description
The simplest model is, when the output of the model doesn't depend on time. A linear time-invariant [LTI](https://en.wikipedia.org/wiki/Linear_time-invariant_system) can be described like such:<br>
$\lambda_2 \frac{d^2 f_\text{foot}(t)}{d t^2} + \lambda_1 \frac{d f_\text{foot}(t)}{d t} + \lambda_0 f_\text{foot}(t) = b(t)$

Alternative literature can be found [here](https://www.daslhub.org/unlv/courses/00coursesUsb/labviewCourseDevelopment/labview-06-DampedCompoundPendulum/2nd%20order04.pdf).

The $\lambda$ are time-invariant model parameters. $f_\text{foot}$ is the force response of the foot to the system input $u(t)$. In our case, the system input $u(t)$ is the sled position $x(t)$. $\frac{d^n f_\text{foot}(t)}{d t^n}$ are the $n$-th order time derivatives. 

In this particular case, a 2nd order system was shown, since it includes a 2nd order derivative.

## 0th order LTI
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

## 1st order LTI
In contrast to the 0th order system, the response also depends on change of velocity.

$\Delta f = -k_1 \Delta x + \mu \Delta v $

# 2nd order LTI
In contrast to the 0th order system, the response also depends on change of velocity $v$ and acceleration $a$.

$\Delta f = -k_1 \Delta x + \mu \Delta v + \lambda \Delta a $

## Response identification
A routine was written, which let the pedal move towards and away from the foot in steps. When resting the foot on the pedal, this can be used to measure the step response of the force and eventually allows to identify the foot model. Below, you can see an example of this step response. <br>
![image](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/49daffe2-1518-4737-8c9a-a470c2ed6acc)

The lower graph shows the pedal position over time. The upper graph the measured force from the loadcell.
One can clearly see the oscillating response of the force, which indicates a time depended behaviour. In technical terms, this indicates a model of greater than 1st order.

# Movement control strategies
## PID
The PID strategy measures the instantaneous deviation $f_e$ and computes a time dependent movement based on the PID parameters. 
The movement correction depends on the $P$, $I$ and $D$ gain.

Whereas <br>
k_p: is proportional gain -> $u_k(t) = k_p f_e(t)$ <br>
k_i: is integral gain -> $u_i(t) = \int_{t=0}^T k_i f_e(t) dt$<br>
k_d: is derivative gain -> $u_d(t) = k_d \frac{\partial f_e(t)}{\partial t}$ <br>

The controller output is the sum of the individual terms <br>
$u(t) = u_k(t) + u_i(t) + u_d(t)$

## MPC
The model predictive control (MPC) strategy  uses a model of the foot to estimate the sled movement which would minimize future force-position deviations from the configured force-position graph. Currently the system is modeled as a 0th order system, which means that the model reacts instantly and has no response time. This assumption reduces the computational complexity and the tuning effort a lot. Even though this assumption is pretty rough, the pedal response feels already pretty good. It's planned to consider time depended behavior in the future.  

Lets assume the pedal is at position $p_0$ which is known by the loadcell reading and the servo position. The position is depicted in the following force-vs-travel diagram, which is configured via the Simhub plugin:<br>
<img width="509" alt="image" src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/3fc328fe-025d-4983-9c6e-6380e1345a98">

Where $f$ is force and $x$ is travel. The desired force-travel behavior is depicted as $g(x)$. Based on the current travel position we can measure the force error $f_e$ as the vertical distance to $g(x)$. 

The blue line depicts the foot model. Moving the pedal closer to the foot will increase the loadcell reading, moving away will decrease the loadcell reading. However, moving the pedal itself changes the target force, as the position $x$ in the force-travel curve changes. 

Now, a new target point $p_1$ is searched, which would minimize upcoming $f_e$. The point is numerically found via [Newton algorithm](https://en.wikipedia.org/wiki/Newton%27s_method). It uses the gradient of the force-travel curve $\frac{\partial g(x)}{\partial x}$ and the slope of the foot model $\frac{\partial f_\text{foot}}{\partial x}$ to find their intersection recursively. 

### Foot model
The reactive force of the foot is modeled as a line in the force-travel diagram. The reactive force increases as the pedal moves towards the foot and decreases when the pedal moves away from the foot. The slope $\frac{\partial f_\text{foot}}{\partial x}$ defines the stiffness of the foot and has the unit kg per mm. Positive $x$ means moving away from the foot.

The foot is modeled like such:<br>
$\Delta f = \frac{\partial f_\text{foot}}{\partial x} \Delta x = -k_1 \Delta x$

### Here is an example of a Newton solver iteration:

The force error is defined as:<br>
$f_e(x_0) = -k_1 x_0 + b - g(x_0)$

$b$ is the intersection of the foot model line with the y-axis. $x_0$ is the current sled position.

The new sled position $x_1$ is found by:<br>  
$x_1 = x_0 - \frac{ f_e(x_0) }{ f'_e(x_0) }$

The linearized force error $f'_e$ is defined as follows:<br>
$f'_e(x_0) = \frac{\partial f_e(x_0) }{ \partial x } = -k_1 -  \frac{\partial g(x_0)}{\partial x}$

For each cycle, the Newton-solver iteration is repeated multiple times.

# Pedal kinematic

## Conversion from loadcell to pedal force

In order to convert the loadcell force $F_l$ to the pedal force $F_p$, the pedal kinematics must be respected. 

We model the pedal as a multi body system as depicted in the following image:

<img width="300" alt="image" src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/a380e683-da61-47ad-a3f3-8e225d94fb2d">

Or in a more reduced [graphic](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/tree/develop/Images/wikipage/Kinematic/PedalKinematicOverview.tex):

<img width="300" alt="image" src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/48b1cdbe-ccc8-43b8-989e-60555b21806f">

The points are defines as follows:<br>
$A$: is the lower pedal plate pivot<br>
$B$: is the pivot where the loadcell rod is connected to the sled<br>
$C$: is the pivot where the loadcell rod is connected to the pedal plate<br>
$D$: is the position where the foot presses on the pedal<br>

The distance $c$ is calculated as follows:<br>
$c =\sqrt{c_{vert}^2 + (c_{hor,0} + x)^2}$.<br>
Where $c_{hor,0}$ is the horizontal distance from $A$ to $B$ when the sled is at is leftmost position. $x$ is the horizontal sled movement. 

The pedal force $F_p$ is defined to be perpendicular to the pedal plate. <br>
The loadcell force $F_l$ is the force measured by the loadcell and in line with line $a$.

The forces applied on the pedal plate are thus $F_p$, $F_A$ and $F_l$. The sum of moments around the lower pivot $A$ must be zero. Fortunately, this cancels out the forces at the pivot point $A$ since their lever is 0:

$\sum M^A = 0 = -F_{l,x} b_y - F_{l,y} b_x - F_{p,x} (b_y + d_y)$

Remember that the coordinate system is aligned with the pedal plate.

The individual parts are as follows:

$F_{p,x} = F_p$ <br>
$F_{p,y} = 0$ <br>
$F_{l,x} = -F_l \cos( \gamma^+ )$ <br>
$F_{l,y} = -F_l \sin( \gamma^+ )$ <br>

$b_x = 0$ <br>
$b_y = b$ <br>
$d_x = 0$ <br>
$d_y = d$ <br>

The angle [gamma](https://en.wikipedia.org/wiki/Law_of_cosines) between the loadcell and the pedal arm is defined as:  <br>
$\gamma = \cos^{-1}( \frac{a^2 + b^2 - c^2}{2ab} ) $

The angle between the pedal y-axis and the loadcell axis is thus: <br>
$\gamma^+ =  90^\circ - \gamma $


Combining these terms yields: <br>
$F_l \cos( \gamma^+ ) b_y - F_p (b_y + d_y) = 0$ <br>
$=>F_p = F_l \cos( \gamma^+ ) \frac{b_y}{(b_y + d_y)}$ <br>
$=>F_p = F_l \cos( 90^\circ - \gamma ) \frac{b_y}{(b_y + d_y)} = F_l \sin( \gamma ) \frac{b_y}{(b_y + d_y)} = F_l \sin( \cos^{-1}( \frac{a^2 + b^2 - c^2}{2ab} ) ) \frac{b_y}{(b_y + d_y)}$

with the [formula](https://en.wikipedia.org/wiki/Inverse_trigonometric_functions)
$\sin( \cos^{-1}(z) ) = 
\sqrt{1-z^2}
$,
the pedal force as a function from the pedal geometry and loadcell force can be derived as: <br>
$F_p = F_l \frac{b_y}{(b_y + d_y)} \sqrt{1- (\frac{a^2 + b^2 - c^2}{2ab})^2}$

Please find trigonometric [formulas](https://www.arndt-bruenner.de/mathe/Allgemein/trigsimpl.htm) here.

## Computation of the pedal face plate angle from sled position
To calcluate the pedal face plate angle $\phi$, we need to compute the angles $\alpha$ and $\alpha^+$. <br>
$\phi = \alpha + \alpha^+$

Where [alpha](https://en.wikipedia.org/wiki/Law_of_cosines) is defined as  <br>
$\alpha = \cos^{-1}( \frac{b^2 + c^2 - a^2}{2bc} ) $.

And $\alpha^+ = \tan^{-1}( \frac{c_{vert}}{c_{hor}})$.

The sled position $x$ influences $c_{hor}$ as follows:<br>
$c_{hor} = c_{hor,0} + x$

Where $c_{hor,0}$ is the horizontal distance, when the sled is at its min position. Positive values of $x$ means, that the sled moves away from the pedal.

## Change of pedal angle depending on sled movement

Since the servo controls the linear axis instead of the pedal angle, we define the sled position $x$ and compute the dependecy of the pedal angle with respect to the sled position via its derivative and the chain-rule

$\frac{\partial \phi}{\partial x} = 
\frac{\partial \phi}{\partial c} 
\frac{\partial c}{\partial x}$

We remember that $\phi = \alpha + \alpha^+$. It follows that <br>
$\frac{\partial \phi}{\partial x} =
\frac{\partial (\alpha + \alpha^+ )}{\partial x} =
\frac{\partial \alpha}{\partial x}
+
\frac{\partial \alpha^+}{\partial x} =
\frac{\partial \alpha}{\partial c}
\frac{\partial c}{\partial x}
+ 
\frac{\partial \alpha^+}{\partial x}
$

With $\alpha = \cos^{-1}( \frac{b^2 + c^2 - a^2}{2bc} ) = \cos^{-1}(z) $, it [follows](https://www.mathe-online.at/mathint/diff1/i_beweisinvWfun.html) that: <br>
$\frac{\partial \alpha}{\partial z} = \frac{\partial \cos^{-1}(z)}{\partial z} = -\frac{1}{\sqrt{1-z^2 }} =
-\frac{1}{\sqrt{1-( \frac{b^2 + c^2 - a^2}{2bc} )^2 }} =
-\frac{1}{\sqrt{1-\cos(\alpha)^2 } } =
-\frac{1}{|\sin(\alpha)| }
$

With the product rule, it follows: <br>
$\frac{\partial z}{\partial c} 
= \frac{\partial \frac{b^2+c^2-a^2}{2bc} }{\partial c} 
= \frac{\partial (b^2+c^2-a^2)(2bc)^{-1} }{\partial c} 
= 2c(2bc)^{-1} - (b^2+c^2-a^2)(2bc)^{-2}2b = \frac{1}{b} - \frac{ b^2+c^2-a^2 }{2bc} \frac{2b}{2bc}= \frac{1}{b} - \frac{\cos(\alpha)}{c}
$

$\frac{\partial \alpha}{\partial c} = 
\frac{\partial \alpha}{\partial z} 
\frac{\partial z}{\partial c} =
-\frac{1}{|\sin(\alpha)| }
( \frac{1}{b} - \frac{\cos(\alpha)}{c} )
$

And: <br>
$\frac{\partial c}{\partial x}
= \frac{\partial \sqrt{c_{vert}^2 + (c_{hor,0} + x)^2} }{\partial x}
= \frac{1}{2}(c_{vert}^2 + (c_{hor,0} + x)^2)^{-\frac{1}{2}} 2 (c_{hor,0} + x) =
\frac{ c_{hor,0} + x }{
\sqrt{ c_{vert}^2 + (c_{hor,0} + x)^2 }
} =
\frac{ c_{hor,0} + x }{c
} =
\cos(\alpha^+)
$

The gradient $\frac{\partial \alpha}{\partial x}$ thus becomes <br>
$\frac{\partial \alpha}{\partial x} =
-\frac{1}{|\sin(\alpha)| }
( \frac{1}{b} - \frac{\cos(\alpha)}{c} )
\cos(\alpha^+)
$

The gradient $\frac{\partial \alpha^+}{\partial x}$ is to be calculated as follows<br>

$\frac{\partial \alpha^+}{\partial x} =
\frac{\partial ( \tan^{-1}( \frac{c_{vert}}{c_{hor}}) )}{\partial x} =
\frac{\partial ( \tan^{-1}( \frac{c_{vert}}{c_{hor,0} + x}) )}{\partial x}
$

With $\frac{\partial \tan^{-1}(i) )}{\partial i} = \frac{1}{1 + i^2}$, [see](https://www.aleph1.info/?call=Puc&permalink=ema11_2_2_Z4), it follows <br>
$\frac{\partial \alpha^+}{\partial x} =
-\frac{1}{1 + ( \frac{c_{vert}}{c_{hor,0} + x} )^2}
\frac{c_{vert}}{(c_{hor,0} + x)^2} =
-\frac{1}{1 + \tan(\alpha^+)^2}
\frac{\tan(\alpha^+)}{(c_{hor,0} + x)}$

With [this](https://socratic.org/questions/how-do-you-simplify-1-tan-2-x-1), it can be simplified to <br>
$\frac{\partial \alpha^+}{\partial x} =
-\cos(\alpha^+)^2
\frac{\tan(\alpha^+)}{(c_{hor,0} + x)} =
-\cos(\alpha^+)^2
\frac{\sin(\alpha^+)}{\cos(\alpha^+)(c_{hor,0} + x)} =
-\cos(\alpha^+)
\frac{ \sin(\alpha^+) }{ (c_{hor,0} + x) } =
-\frac{c_{hor,0} + x}{c}
\frac{ \sin(\alpha^+) }{ (c_{hor,0} + x) }  =
-\frac{ \sin(\alpha^+) }{c} =
-\frac{c_{vert}}{c^2}$

We see that the gradients 
$\frac{\partial \alpha}{\partial x}$ and 
$\frac{\partial \alpha^+}{\partial x}$
are typically negative with positive $x$. It means, that the pedal angle $\phi$ decreases, when the sled moves away from the foot.

## Computation of horizontal pedal force
The horizontal pedal force can be obtained from the pedal angle and the pedal force as: <br>
$F_{p,x} = F_{p}\sin(\phi)$

From the formula it can be seen, that the horizontal pedal force is maximum, when the pedal angle is $90^\circ.$

## Dependency of foot reactive force on pedal angle

### Angular model
We model the foot reactive force to be perpendicular to the pedal angle, such as
$F_f = -k \Delta \phi$. Since the servo controls the linear axis instead of the pedal angle, we define the sled position $x$ and compute the dependency of the foot reaction force with respect to the sled position via its derivative and the chain-rule

$\frac{\partial F_f}{\partial x} = 
\frac{\partial F_f}{\partial \phi} 
\frac{\partial \phi}{\partial x} $

Where
$\frac{\partial F_f}{\partial \phi}
= -k$

### Translational model
Instead of modeling the foot reactive force to be proportional with angular/rotational displacement, it's also possible to model it thus it's proportional to horizontal movement of the pedal<br>
$F_f = -k \Delta x_{hor}$

The horizontal position of the foot/pedal arm can be modelled as such<br>
Where $x_{hor} = (b_y + d_y)\cos(\phi)$

The foot reactive force dependency from the sled position $x$ is thus computed as<br>
$\frac{d F_f}{x} =
\frac{d F_f}{d x_{hor}}
\frac{d x_{hor}}{d \phi}
\frac{d \phi}{d x}
$

Where <br>
$\frac{d F_f}{d x_{hor}} = -k
$

$\frac{d x_{hor}}{d \phi} =
\frac{d (b_y + d_y)\cos(\phi)}{d \phi} =
-(b_y + d_y)\sin(\phi)
$

## Pedal force depending on servo torque
The servo can generate a maximum torque $T$, which is converted with the spindle to an axial force $F_s$ at the pivot point $C$ as

$F_s = 2 \pi T / m \eta$

, [see](https://tech.thk.com/de/products/pdf/de_b17_009.pdf).

$m$ is the spindle pitch. $\eta$ is the spindle efficiency.

The iSV57 130W can generate a maximum hold torque of approx $T=1.1$ Nm, [see](https://www.leadshine.com/downUeditor/image/20220609/26f4270682821c78ce90b12b5bc9e9af.JPG).

The spindle efficiency is assumed to be $\eta = 0.83$, [see](https://tech.thk.com/de/products/pdf/de_b17_009.pdf).

A configuration of a iSV57 130W and a SFU1605 spindle ($m=5\text{mm} = 0.005\text{m}$) would thus give a maximum force of $F_s = \frac{ 2\pi 1.1\text{Nm} }{0.005\text{m}} 0.83 \approx 1150$ N.

With $\epsilon =  \beta - \alpha^+$ the force $F_l$ induced into the loadcell rod can be calculated as

$F_{s,x} = F_l \cos(\epsilon)$<br>
$F_{s,y} = F_l \sin(\epsilon)$<br>

The force $F_{s,y}$ is the radial/perpendicular force to the spindle.

Rearranging the equation gives:
=> $F_l = \frac{F_s}{\cos(\epsilon)}$

Combination with the results from above gives the axial load on the spindle as: <br>
$F_{s,x} = F_l \cos(\epsilon) = F_p \frac{\cos(\epsilon)}{\sin( \gamma )} \frac{(b_y + d_y)}{b_y} $

The axial load is minimized, when $\gamma = \epsilon = 90^\circ$ and suggest to select a pedal geometry accordingly. However, 
selecting $\epsilon = 90^\circ$ creates a singularity of the kinematic and thus would eliminate sled movement to be translated into pedal movement. In other words, the pedal movement will be slow. 


In theory, this should give a maximum achievable pedal force of:<br>
$F_{p,max} = F_{s,x} \frac{\sin( \gamma )}{\cos(\epsilon)} \frac{b_y}{(b_y + d_y)}$,
substituded with the maximum axial force of a ISV57 130W and a 10mm pitch spindle of
$F_{p,max} = \frac{ 2\pi 1.1\text{Nm} }{0.010\text{m}} 0.83 \frac{\sin( \gamma )}{\cos(\epsilon)} \frac{b_y}{(b_y + d_y)}$.

The Simhub plugin was updated to show a live value of the maximum achievable pedal force, in my case 55kg, see <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/4ce1097a-4461-4593-9a3e-e63245a39b14">, <br>
caclulated with the formula from above. However, after reading the pedal states, an even higher maximum achievable pedal force of 88.62kg was observed, see <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/de916856-248e-47b8-8415-98c4700030b7">.

Similarly, for the other pedal, a maximum achievable pedal force of 52kg was predicted, see <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/3b156473-bddb-45f9-9ce3-84bfc306d5bf">.<br>
However, 83kg were observed, see <br>
<img width="300" alt="image" src="https://github.com/user-attachments/assets/809e088f-5eb7-4730-a5e1-6f30680741a8">.<br>

All values indicate the maximum pedal force to be 1.6 times higher (89kg vs. 55kg and 83kg vs. 52kg) than the value estimated by the formula from above. The Simhub plugin was updated to consider the 1.6 correction factor now. Thus, if you are interested in experimenting with different pedal kinematics, the plugin or the formula can give you a rough idea of the maximum achievable pedal force. 






## Pedal angular velocity based on servo RPM
The rate of change of the pedal angle can be derived from <br>
$\frac{d \phi}{d t} = 
\frac{d \phi}{d x} 
\frac{d x}{d t}
$

The first term was already defined above. The second term is the axial velocity we can expect from the spindle-sercvo combo.

With the maximum RPM and spindle pitch $m$, we get:
$\frac{d x}{d t} = RPM * m$


The iSV57 servo has a rated RPM of $5000\frac{\text{rev}}{\text{min}}$, [see](see https://www.leadshine.com/product-detail/iSV-B23130T-S21.html). With a SFU1605 spindle ($m=5$ mm) we can expect 
$\frac{d x}{d t} = \frac{5000 \text{rev}}{60\text{s} }5\frac{ \text{mm} }{\text{rev}} \approx
417 \frac{\text{mm}}{\text{s}}$