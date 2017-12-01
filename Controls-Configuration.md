The default layout of the bottom inventory is merely an example. The player inventory is 100% configurable as well.  
There are two sections: `Controls:` and `Buttons:`. The main difference is that you can't add more controls, remove one of the controls, or change its path. (You can still customize them 100%) You can add as many buttons as you require.  

Controls and Buttons are configured like any other item and can have any amount of attributes. The only difference from items in items.yml and Controls/Buttons are, that a `slot:` attribute is required. If this is missing, the value is not an int, the value is less than 0, or the value is greater than 35 the button is skipped, and an informative error is logged to the console. (_Does not break anything_)  

Buttons are useful for giving players toggle options, teleports, and other actions. E.g. as in the default giving the player the possibility to teleport back to the spawn in _Main_. This is useful if they get stuck anywhere due to a configuration error.  

If you do not want any buttons; set the Buttons section to: `Buttons: {}`<br><br>

_Rundown:_  
* You can only have four Controls, but any amount of Buttons.
* Controls and Buttons are 100% customizable.
* Buttons and Controls can be identical, with or without different attributes.
* Requires a `slot:` attribute.
* Disable buttons with: `Buttons: {}`