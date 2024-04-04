# Conversion from loadcell to pedal force

In order to convert the loadcell force $F_l$ to the pedal force $F_p$, the pedal kinematics must be respected. 

We model the pedal as a multi body system as depicted in the following image:

<img width="533" alt="Bildschirmfoto 2024-04-04 um 12 44 01" src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/4b88dfb4-0dba-42c1-8a40-854c21f107ab">

The pedal force $F_p$ is defined to be perpendicular to the pedal plate. The loadcell force $F_l$ is the force measured by the loadcell and in line with line $a$.

The sum of moments around the lower pivot A must be zero:

$\sum M^A = 0 = F_{l,x} * b_y + F_{l,y} * b_x - F_{p,x} * (b_y + d_y)$

The individual parts are as follows:

$F_{p,x} = 0$

$F_{p,y} = F_p$

$F_{l,x} = F_l * \cos( \gamma )$

$F_{l,y} = F_l * \sin( \gamma )$

$b_x = 0$

$b_y = b$

$d_x = 0$

$d_y = d$

The angle [gamma](https://en.wikipedia.org/wiki/Law_of_cosines) between the loadcell and the pedal arm is defined as:

$\gamma = \cos^{-1}( \frac{a^2 + b^2 - c^2}{2ab} ) $

The angle between the pedal y-axis and the loadcell axis is thus:

$\gamma^+ =  90^\circ - \gamma $


Combining these terms yields:

$F_l * \cos( \gamma ) * b_y - F_p * (b_y + d_y) = 0$

$=>F_p = F_l * \cos( \gamma^+ ) * \frac{b_y}{(b_y + d_y)}$

$=>F_p = F_l * \cos( 90^\circ - \gamma ) * \frac{b_y}{(b_y + d_y)} = F_l * \sin( \gamma ) * \frac{b_y}{(b_y + d_y)} = F_l * \sin( \cos^{-1}( \frac{a^2 + b^2 - c^2}{2ab} ) ) * \frac{b_y}{(b_y + d_y)}$

with the [formula](https://en.wikipedia.org/wiki/Inverse_trigonometric_functions)
$\sin( \cos^{-1}(z) ) = 
\sqrt{1-z^2}
$

From that, the pedal force as a function from the pedal geometry and loadcell force can be derived as:

$F_p = F_l * \frac{b_y}{(b_y + d_y)} * \sqrt{1- (\frac{a^2 + b^2 - c^2}{2ab})^2}$


