# Dev section (in work)

<img width="600" alt="image" src="https://github.com/user-attachments/assets/348dc83b-4a86-4a8b-8271-60a7089de0be">

$F_t - F_p - m_f \ddot x - b_f \dot x - k_f (x - x_t) = 0$

$F_t$: Target force applied by the user 

$F_p$: Force induced by the pedal

$x$: horizontal position

$x_t$: offset target position

$m_f$: foot mass parameter

$b_f$: foot friction parameter

$k_f$: foot stiffness parameter



# Simulation
A [Python script](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/develop/Validation/SimulatePedalResponse.py) to simulate the closed-loop response can be found here.

The script simulates the dynamic model of the foot and includes the PID interaction of the pedal. 
The top right plot shows the target force-travel curve parameterized. 

The top left plot shows the foot/pedal position over time. 

The middle right plot shows the forces, whereas $F_{user}$ is the force intentionally applied by the user, resulting in a desired position change of the pedal. $F_{target}$ is the target force taken from the force-curve, when the pedal is at position $x(t)$. $F_{servo}$ is the force outputed by the servo. The left center and left bottom plots show the velocity and acceleration of the pedal. The right bottom plot shows the force deviation. 

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/d538f88f-e96a-47e3-883a-1a9010da85f9">


In the begining of the simulation, the pedal/foot is at 0m and 0N steady state. After 0.2s, the user applies a fixed foot presure of 500N, ultimately causing a position, velocity and acceleration change by the FFB pedal. 


The simulation takes into account the foot parameters $m_f$, $b_f$ and $k_f$ and the PI-parameters. Try playing around with the parameters to see how the impact the simulation. Especially adjusting the PI parameters might give you valuable insight in the tuning process of the real pedal. 



