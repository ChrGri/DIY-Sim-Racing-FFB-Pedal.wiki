# Conversion from loadcell to pedal force

In order to convert the loadcell force $F_l$ to the pedal force $F_p$, the pedal kinematics must be respected. 

We model the pedal as a multi body system as depicted in the following image:

<img width="300" alt="image" src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/a380e683-da61-47ad-a3f3-8e225d94fb2d">

Or in a more beautiful and reduced [graphic](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/tree/develop/Images/wikipage/Kinematic/PedalKinematicOverview.tex):



<img width="300" alt="image" src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/48b1cdbe-ccc8-43b8-989e-60555b21806f">


The points are defines as follows:<br>
$A$: is the lower pedal plate pivot<br>
$B$: is the pivot where the loadcell rod is connected to the sled<br>
$C$: is the pivot where the loadcell rod is connected to the pedal plate<br>
$D$: is the position where the foot presses on the pedal<br>


The pedal force $F_p$ is defined to be perpendicular to the pedal plate. <br>
The loadcell force $F_l$ is the force measured by the loadcell and in line with line $a$.

The forces applied on the pedal plate are thus $F_p$, $F_A$ and $F_l$. The sum of moments around the lower pivot $A$ must be zero. Fortunately, this cancels out the forces at the pivot point $A$ since their lever is 0:

$\sum M^A = 0 = F_{l,x} b_y + F_{l,y} b_x - F_{p,x} (b_y + d_y)$


Remember that the coordinate system is aligned with the pedal plate.

The individual parts are as follows:

$F_{p,x} = F_p$ <br>
$F_{p,y} = 0$ <br>
$F_{l,x} = F_l \cos( \gamma^+ )$ <br>
$F_{l,y} = F_l \sin( \gamma^+ )$ <br>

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


# Computation of the pedal face plate angle from sled position
To calcluate the pedal face plate angle $\phi$, we need to compute the angles $\alpha$ and $\alpha^+$. <br>
$\phi = \alpha + \alpha^+$

Where [alpha](https://en.wikipedia.org/wiki/Law_of_cosines) is defined as  <br>
$\alpha = \cos^{-1}( \frac{b^2 + c^2 - a^2}{2bc} ) $.

And $\alpha^+ = \tan^{-1}( \frac{c_{vert}}{c_{hor}})$.

The sled position $x$ influences $c_{hor}$ as follows:<br>
$c_{hor} = c_{hor,0} + x$

Where $c_{hor,0}$ is the horizontal distance, when the sled is at its min position. Positive values of $x$ means, that the sled moves away from the pedal.

The distance $c$ is calculated as follows:<br>
$c =\sqrt{c_{vert}^2 + (c_{hor,0} + x)^2}$.


# Change of pedal angle depending on sled movement

Since the servo controls the linear axis instead of the pedal angle, we define the sled position $x$ and compute the dependecy of the pedal angle with respect to the sled position via its derivative and the chain-rule

$\frac{\partial \phi}{\partial x} = 
\frac{\partial \phi}{\partial c} 
\frac{\partial c}{\partial x}$

We remember that $\phi = \alpha + \alpha^+$. It follows that <br>
$\frac{\partial \phi}{\partial c} =
\frac{\partial (\alpha + \alpha^+ )}{\partial c} =
\frac{\partial \alpha}{\partial c} + \frac{\partial \alpha^+}{\partial c}
 $ <br>
and reformulate $\frac{\partial F_f}{\partial x}$ to <br>
$\frac{\partial \phi}{\partial x} = 
( \frac{\partial \alpha}{\partial c} + \frac{\partial \alpha^+}{\partial c} )
\frac{\partial c}{\partial x} =
\frac{\partial \alpha}{\partial c}
\frac{\partial c}{\partial x}
+ 
\frac{\partial \alpha^+}{\partial x}
$



With $\alpha = \cos^{-1}( \frac{b^2 + c^2 - a^2}{2bc} ) = \cos^{-1}(z) $, it [follows](https://www.mathe-online.at/mathint/diff1/i_beweisinvWfun.html) that: <br>
$\frac{\partial \alpha}{\partial z} = \frac{\partial \cos^{-1}(z)}{\partial z} = -\frac{1}{\sqrt{1-z^2 }}$.



With the product rule, it follows: <br>
$\frac{\partial z}{\partial c} 
= \frac{\partial \frac{b^2+c^2-a^2}{2bc} }{\partial c} 
= \frac{\partial (b^2+c^2-a^2)(2bc)^{-1} }{\partial c} 
= 2c(2bc)^{-1} - (b^2+c^2-a^2)(2bc)^{-2}2b$.

$\frac{\partial \alpha}{\partial c} = 
\frac{\partial \alpha}{\partial z} 
\frac{\partial z}{\partial c} =
-\frac{1}{\sqrt{1-( \frac{b^2 + c^2 - a^2}{2bc} )^2 }}
( \frac{2c}{2bc} - \frac{b^2+c^2-a^2}{4(bc)^2}2b )
$

And: <br>
$\frac{\partial c}{\partial x}
= \frac{\partial \sqrt{c_{vert}^2 + (c_{hor,0} + x)^2} }{\partial x}
= \frac{1}{2}(c_{vert}^2 + (c_{hor} + x)^2)^{-\frac{1}{2}} 2 (c_{hor} + x)$



$\frac{\partial \alpha^+}{\partial x} =
\frac{\partial ( \tan^{-1}( \frac{c_{vert}}{c_{hor}}) )}{\partial x} =
\frac{\partial ( \tan^{-1}( \frac{c_{vert}}{c_{hor,0} + x}) )}{\partial x}
$

With $\frac{\partial \tan^{-1}(i) )}{\partial i} = \frac{1}{1 + i^2}$, [see](https://www.aleph1.info/?call=Puc&permalink=ema11_2_2_Z4), it follows <br>
$\frac{\partial \alpha^+}{\partial x} =
-\frac{1}{1 + ( \frac{c_{vert}}{c_{hor,0} + x} )^2}
\frac{c_{vert}}{(c_{hor,0} + x)^2}
$









# Computation of horizontal pedal force
The horizontal pedal force can be obtained from the pedal angle and the pedal force as: <br>
$F_{p,x} = F_{p}\sin(\phi)$

From the formula it can be seen, that the horizontal pedal force is maximum, when the pedal angle is $90^\circ.$








# Dependency of foot reactive force on pedal angle

We model the foot reactive force to be perpendicular to the pedal angle, such as
$F_f = k \Delta \phi$. Since the servo controls the linear axis instead of the pedal angle, we define the sled position $x$ and compute the dependecy of the foot reaction force with respect to the sled position via its derivative and the chain-rule

$\frac{\partial F_f}{\partial x} = 
\frac{\partial F_f}{\partial \phi} 
\frac{\partial \phi}{\partial c} 
\frac{\partial c}{\partial x}$

Where
$\frac{\partial F_f}{\partial \phi}
= k$

We remember that $\phi = \alpha + \alpha^+$. It follows that <br>
$\frac{\partial \phi}{\partial c} =
\frac{\partial (\alpha + \alpha^+ )}{\partial c} =
\frac{\partial \alpha}{\partial c} + \frac{\partial \alpha^+}{\partial c}
 $ <br>
and reformulate $\frac{\partial F_f}{\partial x}$ to <br>
$\frac{\partial F_f}{\partial x} = 
\frac{\partial F_f}{\partial \phi} 
( \frac{\partial \alpha}{\partial c} + \frac{\partial \alpha^+}{\partial c} )
\frac{\partial c}{\partial x} =
\frac{\partial F_f}{\partial \phi} 
\frac{\partial \alpha}{\partial c}
\frac{\partial c}{\partial x}
+
\frac{\partial F_f}{\partial \phi} 
\frac{\partial \alpha^+}{\partial x}
$



With $\alpha = \cos^{-1}( \frac{b^2 + c^2 - a^2}{2bc} ) = \cos^{-1}(z) $, it [follows](https://www.mathe-online.at/mathint/diff1/i_beweisinvWfun.html) that: <br>
$\frac{\partial \alpha}{\partial z} = \frac{\partial \cos^{-1}(z)}{\partial z} = -\frac{1}{\sqrt{1-z^2 }}$.



With the product rule, it follows: <br>
$\frac{\partial z}{\partial c} 
= \frac{\partial \frac{b^2+c^2-a^2}{2bc} }{\partial c} 
= \frac{\partial (b^2+c^2-a^2)(2bc)^{-1} }{\partial c} 
= 2c(2bc)^{-1} - (b^2+c^2-a^2)(2bc)^{-2}2b$.

$\frac{\partial \alpha}{\partial c} = 
\frac{\partial \alpha}{\partial z} 
\frac{\partial z}{\partial c} =
-\frac{1}{\sqrt{1-( \frac{b^2 + c^2 - a^2}{2bc} )^2 }}
( \frac{2c}{2bc} - \frac{b^2+c^2-a^2}{4(bc)^2}2b )
$

And: <br>
$\frac{\partial c}{\partial x}
= \frac{\partial \sqrt{c_{vert}^2 + (c_{hor,0} + x)^2} }{\partial x}
= \frac{1}{2}(c_{vert}^2 + (c_{hor} + x)^2)^{-\frac{1}{2}} 2 (c_{hor} + x)$



$\frac{\partial \alpha^+}{\partial x} =
\frac{\partial ( \tan^{-1}( \frac{c_{vert}}{c_{hor}}) )}{\partial x} =
\frac{\partial ( \tan^{-1}( \frac{c_{vert}}{c_{hor,0} + x}) )}{\partial x}
$

With $\frac{\partial \tan^{-1}(i) )}{\partial i} = \frac{1}{1 + i^2}$, [see](https://www.aleph1.info/?call=Puc&permalink=ema11_2_2_Z4), it follows <br>
$\frac{\partial \alpha^+}{\partial x} =
-\frac{1}{1 + ( \frac{c_{vert}}{c_{hor,0} + x} )^2}
\frac{c_{vert}}{(c_{hor,0} + x)^2}
$





Combining all the derivartives gives the foot reactive force dependecy from sled position. 


# Pedal force depending on servo torque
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



# Pedal angular velocity based on servo RPM
The iSV57 servo has a rated RPM of $5000\frac{\text{rev}}{\text{min}}$, [see](see https://www.leadshine.com/product-detail/iSV-B23130T-S21.html). The angular velocity of the pedal is: <br>
$\frac{d \phi}{d t} = \frac{d (\alpha + \alpha^+)}{d t} = \frac{d \alpha}{d t} + \frac{d \alpha^+}{d t}$

Whereas:<br>
$\frac{d \alpha}{d t} = \frac{d (\cos^{-1}( \frac{b^2 + c^2 - a^2}{2bc} ))}{d t}$

We substitute $z = \frac{b^2 + c^2 - a^2}{2bc}$ and use chain rule to compute the derivative <br>
$\frac{d \alpha}{d t} = \frac{d \alpha}{d z}\frac{d z}{d c} \frac{d c}{d x} \frac{d x}{d t}$

With <br>
$\frac{d \alpha}{d z} = -\frac{1}{\sqrt{1-z^2 }}$


Furthermore: <br>
$\frac{\partial z}{\partial c} 
= \frac{\partial \frac{b^2-c^2-a^2}{2bc} }{\partial c} 
= \frac{\partial (b^2-c^2-a^2)(2bc)^{-1} }{\partial c} 
= 2c(2bc)^{-1} + (b^2+c^2-a^2)(-2bc)^{-2}2b$.

And: <br>
$\frac{\partial c}{\partial x}
= \frac{\partial \sqrt{c_{vert}^2 + (c_{vert} + x)^2} }{\partial x}
= \frac{1}{2}(c_{vert}^2 + (c_{hor} + x)^2)^{-\frac{1}{2}} 2 (c_{hor} + x)$

With the maximum RPM and spindle pitch $m$, we get:
$\frac{d x}{d t} = RPM * m$


And:<br>
$\frac{d \alpha^+}{d t} = \frac{d (\tan^{-1}( \frac{c_{vert}}{c_{hor}}))}{d t}$



