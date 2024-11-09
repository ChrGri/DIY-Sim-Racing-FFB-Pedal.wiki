# Step/Dir port

# RS232 port (config/debug port)
On the topside of the iSV57 servo, the RS232 port can be found, over which the ESP can obtain servo states and parameterize its settings.

![image](https://github.com/user-attachments/assets/2d292eaf-2b05-42e5-8dc8-486cabdc5997)

To communicate with the servo via the RS232 port, the communication structure was reverse engineered.


## Analog signal
The picture below shows the voltage over time of the servos Rx (channel 1) and Tx (channel 2) ports, probed while the ESP was connected <br>
![image](https://github.com/user-attachments/assets/7a160dea-f1a6-49d5-b5f2-bdfba8b0a451)
The osciloscopes settings are: <br>
5V/div<br>
5ms/div

One can see, that the channels have low levels of -5V and high levelsd of +5V.
The latency between the end of a hosts Tx burst (channel 1) and the start of the clients burst (channel 2) was up to 3.5ms. 

## Digital signal
The analog signals form a serial communication, which can be analyzed and decoded with, e.g. [sigrok](https://sigrok.org/wiki/Main_Page).

An example of the decoded bursts is shown below <br>
![image](https://github.com/user-attachments/assets/912fbb8b-cc35-4a0b-9c42-5554b1deef0d)
The picture was taken in sigrok, where the modbus decoder was selected with the setting as shown below <br>
![image](https://github.com/user-attachments/assets/9c5a5b11-652d-41c5-a894-06393d5601b8)

With some knowledge about the data structure and the register addresses, the numbers can be interpreted like such <br>
![image](https://github.com/user-attachments/assets/817dd144-1f71-4887-8d64-b8400785976f)
