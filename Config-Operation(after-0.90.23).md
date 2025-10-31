## Config folder location
Starting with version 0.90.23, we've revised how configuration files are handled. All settings are now stored in a dedicated folder: <br>
`C:\Program Files (x86)\SimHub\PluginsData\Common\DiyFfbPedal\configs.`<br>

## Config operation
Additionally, key configuration actions—including "**Read config from pedal**", "**Send config to Pedal**", "**Load config from json**", "**expert config to json**", and "**set default**"—are no longer visible as direct buttons. They have been conveniently moved to the right-click context menu on the new config list.<br>
![config listbox](https://github.com/ChrGri/DIY-Sim-Racing-FFB-Pedal/blob/a131cf5c0cd85943322254014819b9958a03aed1/Images/wikipage/Wiki-config-operation-1.png)
<separator>
### Preview
Opens a new window displaying the detailed settings of the selected configuration.<br>
### Apply
Reads the selected configuration to the UI and sends it to the pedal, but **_does not save it to the pedal's EEPROM (temporary use)_**.<br>
### Set Default.
Reads the selected configuration and sends it to the pedal, then _**saves it to the pedal's EEPROM as the new default setting**_. (Note: This action does not update the current UI view.).<br>
### Refresh List
Refreshes the list of available configurations.<br>
### Overwrite
Updates and **_overwrites_** the selected configuration with the current settings being edited.<br>
### Save as New Config
Saves the current settings being edited as a brand new configuration.<br>
### Add New Config
Creates a new configuration using default values.<br>
### Reset Editing Config
Resets the current configuration being edited to default values.<br>

