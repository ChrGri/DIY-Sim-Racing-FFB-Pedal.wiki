#  Profile List System Overview
The Profile List system allows users to store, manage, and load distinct settings for their driving pedals (Clutch, Brake, Throttle) tailored for various virtual vehicles or racing scenarios. Each Profile contains a complete set of config mapping and assist effects parameters.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/e2bb109dfdba430fb74573385c590f55deb2dd3c/Images/wikipage/wiki-profile-list-1.png" Width="900">
### 1. List Operations and Basic Controls

| Item | Description |
| :--- | :--- |
| **Profile List** | Displays all saved configuration names (e.g., `Test1`, `Test2`). |
| **Car ID** | Field Car ID associated with this Profile use for profile automatic switch. Please bind the value of `DataCorePlugin.GameData.CarId`. |
| **Clutch / Brake / Throttle** | Each control section includes the pedal's **Config** (selected via dropdown) and related **Effects** (e.g., `ABS`, `TC`, `RPM`, etc.). |
| **Clear** (Button) | Clears all current configuration settings for the specific control (Clutch, Brake, or Throttle). |


### 2. Right-Click Menu Detailed Explanation
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/e2bb109dfdba430fb74573385c590f55deb2dd3c/Images/wikipage/wiki-profile-list-2.png" Width="900">

Users can right-click on any Profile in the list to access the following management options:

| Menu Item | Function Description |
| :--- | :--- |
| **Read** | **Reads the Profile** from the list and imports them into editor.  |
| **Apply** | **Loads to editor and apply** the selected Profile.  |
| **Overwrite** | Save **current editing profiles** and permanently replaces the contents of the selected Profile. |
| **Save as New Profile** | Saves **current editing profiles** as a completely new Profile. The user will be prompted to enter a new name. |
| **Rename** | Modifies the name of the selected Profile in the list. |
| **Add new Profile** | Creates a new, blank Profile. |
| **Refresh List** | Reloads the folder where the profile files are stored and updates the list display. Useful after manually adding or modifying files. |
| **Delete** | Permanently removes the selected Profile from the system. *(This action is irreversible and should be used with caution.)* |

## Car ID Binding and Automatic Switching
This section details how Profiles are linked to specific virtual vehicles and the function that automates the switching process.<br>
* Find the property value:
1. Navigate to SimHub Available Properties.
2. Find CarID (DataCorePlugin.GameData.CarId).
3. Right-click the property.
4. Select Copy value.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/e2bb109dfdba430fb74573385c590f55deb2dd3c/Images/wikipage/wiki-profile-list-4.png" Width="500"><br>
* Paste into Profile:
1. Read the profile for binding.
2. Right click on the CarId textbox
3. Paste the value you just copied
4. Overwrite the Porfile.<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/e2bb109dfdba430fb74573385c590f55deb2dd3c/Images/wikipage/wiki-profile-list-7.png" Width="500"><br>
* Enable Automatic Profile Switch in System Setting

## Simhub action for Profile list operation
DIY FFB Pedal dashboard also provide the simhub action in below for profile operation.<br>
* Previous Profile
* Next Profile
* ApplyProfile
You can find them in the `Simhub action and trigger`<br>
<img src="https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/e2bb109dfdba430fb74573385c590f55deb2dd3c/Images/wikipage/wiki-profile-list-8.png" Width="500"><br>