# Step/Dir port

# RS232 port (config/debug port)
The picture below shows the voltage over time of the servos Rx (channel 1) and Tx (channel 2) ports, probed while the ESP was connected <br>
![image](https://github.com/user-attachments/assets/7a160dea-f1a6-49d5-b5f2-bdfba8b0a451)
The osciloscopes settings are: <br>
5V/div<br>
5ms/div

One can see, that the channels have low levels of -5V and high levelsd of +5V.
The latency between the end of a hosts Tx burst (channel 1) and the start of the clients burst (channel 2) was up to 3.5ms. 
