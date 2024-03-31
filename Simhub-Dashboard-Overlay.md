The overlay was design to add into the dash currently use.
# Binding Overlay Toggle<br>
Open the _**Controls and Events**_ tab in left menu.<br>
And bind the prefered shortcut with _**OverlayToggle**_.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/7b052dd50cfedf97e90c85d4181591fc32b1252b/Images/wikipage/Wiki-Dash_overlaytoggle_binding.png" Width="600"> <br>
<br>
# Edit Device Screen setting(for none touch screen)<br>
First import the sample overlay dashboard. [Link](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/tree/ba49513cc4b4d1f1a55272620636b3ebf0530fa4/SimhubDash)
In device setting, click Screen settings.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/ba49513cc4b4d1f1a55272620636b3ebf0530fa4/Images/wikipage/Wiki-Dash_screen_setting-1.png" Width="600"> <br>
In screen settings, enable the _**Information overlay**_.<br>
and select _**FFB pedal Dash overlay**_ <br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/ba49513cc4b4d1f1a55272620636b3ebf0530fa4/Images/wikipage/Wiki-Dash_screen_setting-2.png" Width="600"> <br>
<br>
# Edit current dashboard ( for touch screen device)
Open the _**Dash Studio**_ in left menu, import the example dash.<br>
Example Dash can be found [HERE](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/70ed739d11af442a086562ea19727254379f62ab/SimhubDash/FFB%20Pedal%20Dash.simhubdash)<br>
Click the _**MORE**_ of prefered the dashboard, choose _**Edit Dashboard**_.<br>
Click _**Dashboard**_ in topmenu, choose _**Manage screens**_ .<br>
In manage sereens, _**Add screen**_ , can be naming as overlay.<br>
Click conditional overlay screen for the added screen.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/7b052dd50cfedf97e90c85d4181591fc32b1252b/Images/wikipage/Wiki-Dash_manage_screen.png" Width="700"><br>
<br>
Click the _**Edit**_ next to conditon.<br>
Click Use _**Ncalc**_.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/7b052dd50cfedf97e90c85d4181591fc32b1252b/Images/wikipage/Wiki-Dash_manage_screen_Ncalc_bind.png" Width="500"><br>
<br>
paste the Ncalc formula:  **if([DIY_FFB_Pedal.Overlay_display]==1,true,false)**
<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/7b052dd50cfedf97e90c85d4181591fc32b1252b/Images/wikipage/Wiki-Dash_manage_screen_Ncalc_bind_2.png" Width="500"><br>
Then click _**OK**_ to leave Ncalc binding.<br>
<br>
Back to imported example Dash **without closing editor**, choose _**More**_ and _**Edit dashboard**_.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/7b052dd50cfedf97e90c85d4181591fc32b1252b/Images/wikipage/Wiki-Dash_manage_overlay_copy.png" Width="800"><br>
_**Copy**_ the "Profile layer" and "effects" layer.<br>
<br>
Back to the prefered Dashboard, in the overlay screen just added, paste this 2 layer.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/7b052dd50cfedf97e90c85d4181591fc32b1252b/Images/wikipage/Wiki-Dash_manage_overlay_paste.png" Width="800"><br>
<br>
_**Save**_ Dashboard and done.
Now, the binding shortcut can use to toggle overlay in the prefered dash.



