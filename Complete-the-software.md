# Check loadcell polarity
Once the pedal succesfully homed, it should be able to move under pressure. Slightly press on the pedal faceplate to verify. If it's not reacting, slightly pull on the pedal faceplate. If its moving now, go to the Simhub plugin, enable "reverse LC reading" and restart the pedal.

![image](https://github.com/user-attachments/assets/ae45fb62-7e18-465e-a07c-f3a891cdf0ab)

# Parameterize pedal kinematic
The ESP reads the loadcell value and converts it to the [force applied at the pedal faceplate](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/wiki/Pedal-kinematic). In order to do so, the ESP needs the geometry of the pedal. Please go to the Simhub plugin, open the "PEDAL KINEMTAIC" tab and adjust the values according to your pedal. <br>
![image](https://github.com/user-attachments/assets/28d04231-fe65-40bb-a42e-b122bb46a51e)

The distances in the plugin translate as follows to the following scematic:<br>
<img width="300" alt="image" src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/assets/21274895/a380e683-da61-47ad-a3f3-8e225d94fb2d">

OA: $c_{hor}$ <br>
OC: $b$ <br>
CD: $d$ <br>
CB: $a$ <br>
AB: $c_{ver}$ <br>

# Check if iSV57 was detected
