# Don't assemble electrical parts into pedal before you test them<br>
## Test the electrical parts<br>
1. Only assmeble control PCB, power PCB, servo, linear module, PSU and loadcell together for testing<br>
<img width="824" alt="Wiring" src="https://github.com/user-attachments/assets/4acac8ed-c9c9-4b0d-9047-3788c891cf8c"><br>
2. Power on servo first then ESP32, it's the booting procedure, to see if linear module moved or not.<br>
3. Disable Arduino plugin or make Arduino pludin not to scan ESP32 port.<br>
4. Connect ESP32 to Plugin selecting correct com port and click connect.<br>
5. If no connection issue, click restart pedal in the advanced mode.<br>
6. Check Serial monitor, there is the booting message will out.<br>
## check list for the booting message<br>
Check item           |  Discription
:-------------------------:|:-------------------------:
| iSV57 slaveId found:| the value should be 1, if showed 0, check your wiring, also the wire conductivity |
| Target Version:XXX, source version 255 | Target version is the config version of the firmware, Source version is the config verison inside of eeprom, send a config to make all function work| 
| Offset | this is the ADC voltage offset, should not be 0, if it's showed 0, check ADS1256 or loadcell is connect well. |
| Variance est and stddev est. | Variance est. comes from ADC variance estimation, some situation can be 0, but still check the stddev est should not be 0. if stddev is 0, check ADS1256. |
| Max Position is 17600 |Max Position is the max step of the travel, if it lower than 5000, should check somewhere stuck make the servo current high |
| Setup End | All function is work, if stuck at booting, check the  wiring and or somewhere is not moved smooth |
