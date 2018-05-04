The inventory arrays of **ProInterface** are called maps. A map can be any rectangular/square size you want e.g. `50 x 50`, `20 x 80`, `43 x 377`. The only requirement for a map is that every row is the same length. The plugin comes with 4 pre-configured example maps for you to explore and get an idea of how the configuration works. Creating your own maps is really easy. This page explains the different attributes a map can have, how to set them up properly and provide a few useful tips for creating them.
<br>

To add a new map simply create a new folder in the Maps folder. (NameOfMap.yml)

_N.B. The folder must contain Main.yml contains at least _title_, _spawn_, and _map_._  
<br>

**Important:**  
If you use color codes in your title you have to use single quotes: `'&eYour title'`. _If you get a YAML error when you use `/pi reload` do **NOT** press yes when notepad++ asks if you want to reload. This will reset the whole configuration and you will lose everything! Press no, take a backup, fix the error, and try again._ (This error can also be caused by an incorrectly configured map.)
<br><br>

### Attributes:
_Attributes with a * are required. The rest are optional._

| Attribute| Type | Example | Description |
| :---: | :---: | :---: | :---: |
| Title:* | String | '&a&lMain Map' | Set the title of the GUI. Supports colorcodes and symbols. |
| Spawn:'*' | int,int<br>x,y | 4,4 | Spawn is only required for Main. Natural numbers only, meaning no decimal and no negative numbers. The spawn attribute is used for the item teleport attribute and the /pg set command. _See the guide below for determining coordinates_  |
| Void: | String | Void | Default is null/none/air. Use any of the items set in Items in the file. Fills the empty area outside the map/array. Not walkable and item attributes are ignored. |
| ShowHeads: | boolean | false | This option hides all player heads if set to false (Default is true). Furthermore, setting this to false also ignores the following item attributes: toggle, teleport, commands, and close if walked onto. These attributes are still valid if the item is clicked. |
| Map:* | 2dArray |  | _See the guide below._ |  

<br>

### Map Configuration:
Maps can seem a bit intimidating to create and configure at first. This is actually really easy once you understand the concept and follow the tips and tricks provided here.

Below is the default _Main_ map configuration aswell as the resulting in-game map:<br>
![](https://i.imgur.com/X9tKLuK.png)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![](https://media.giphy.com/media/3o6fJbRWVXgG86LIkg/giphy.gif)

The map consists of items configured inside each file in the Items section. As you can see above every item name has the same amount of characters. This is a great rule to follow. Using mixed character lengths _will_ make your maps look weird and confusing. Pick a character length and stick to it. You can use numbers as well, though that can become really confusing with a lot of different items. Of course, you can pick a character length of 4 for one map and 7 for another. (If you plan on using 'null' i recommend sticking to a length of four).

The spacing between commas are optional and can be as long as you want. However, this does not include the spacing at the beginning of each row. You have to use a double space. If you are using Notepad++ the text will change from black to grey with the correct indentation.

Using '_null_' will place walkable air/nothing.  
Using '_a random name_' will place non-walkable air/nothing. (The name can't match an item in your Items section)
<br><br>

### Coordinates:
Picking coordinates for the spawn attribute, item teleport attribute, and the /set command is explained below:  
![](https://i.imgur.com/RuVXwh9.png)
X = Count from 0,0 to the column containing the location.  
Y = Count from X,0 to the row containing the location.  
_Start from 0 when counting._

<br>

_If anything is still unclear send me a message on Spigot or join the discord server [here](https://discordapp.com/invite/8YVeFHe)._