# Wheel Slip Notification
The notification was sent a vibration to pedal to show the slip level was reach your setup value.<br>
You can configure the notification _trigger_, notification _Amplitude_ and notification _frequency_.<br>
The effect will almost overcast the ABS vibration, so suggest using the function with non-supported ABS game.<br>

# Notification Binding
Dashboard didnt calculate the slip value, and simhub didnt provide the value aswell. So need get the value from other plugin.<br>
The **_shakeit motors_** plugin was calcuted the value and the value can be export as property.<br>
Remember to enable the plugin in simhub setting menu.<br>
Scroll down to wheel lock section, and in the right hand, enable expert output as property, also keyin the property name you prefer in the below textbox.<br>
![](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/25eb67b6c5d8c9f64f3ea87a1a31fc1bc9e52b1e/Images/wikipage/wiki-bind-effect-shakeit.png)
Back to the Avaiable properties tab in the left menu, and serach the name you just keyin. FInd the property, right click and select **_copy name_**
![](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/25eb67b6c5d8c9f64f3ea87a1a31fc1bc9e52b1e/Images/wikipage/wiki-bind-effect-property.png)
Back to FFB Pedal Dashboard, find the wheelslip tab, you will found a textbox, right click and paste the value you just copied.<br>
Click Bind button to bind the value to Dashboard.<br>
![](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/25eb67b6c5d8c9f64f3ea87a1a31fc1bc9e52b1e/Images/wikipage/wiki-bind-effect-bind.png)
