All maps consist of items. Those items are 100% customizable and can have many different attributes. All of which are explained on this page. To create an item you simply add another _unique_ section in the Items section in the maps file. (can't be null!) Once you have added a path you add the different settings and attributes you want the item to have.  

The map items are not checked by its name, lore, amount, attributes etc. They are merely checked by their position on the map. Therefore, items can be visually 100% identical (in different paths) and still behave differently based on their individual attributes.  

_Remark:_ This section covers **a lot** and can seem overwhelming. Check out some of the pre-configured items while you read this and play around with some of the settings.<br><br>

**Important:**  
If you use color codes in a string, configure an `item:` with a `:` or numbers, or use modifiers in your commands you have to use single quotes: `'&eYour string'`. _If you get a YAML error when you use `/pi reload` do **NOT** press yes when notepad++ asks if you want to reload. This will reset the whole configuration and you will lose everything! Press no, take a backup, fix the error, and try again._
<br><br>

## Required setting:  
Only one setting is required to create a valid item. Pick one of the below: (_Cannot contain both._)  

| Option | Type | Examples | Description |
| :---: | :---: | :---: | :---: |
| item: | String<br>or<br>Integer| Stone<br>Stone:1<br>1:1 | Items are case-insensitive. An item is created from a Material ID or Material Name and optionally a Data value. Material and Data are separated by a colon. |
| head: | Playername<br>or<br>URL | Benz56<br>[URL Example](https://i.imgur.com/KwVSotI.png) | Use either a playername or a head URL. |  
<br>

## Visual optional settings:  
All of the settings below affect the item visually.  

| Setting | Type | Default | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Example&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Description |
| :---: | :---: | :---: | :---: | :---: |
| name: | String | none | '&aGrass' | Set the name of the item/head. Supports placeholders from PlaceholderAPI. _%player_name% is supported without PlaceholderAPI._ |
| lore: | List | none | lore:<br>&nbsp;&nbsp;- '&aHi'<br>&nbsp;&nbsp;- '&e%player_name%' | Set the lore of the item/head. Supports placeholders from PlaceholderAPI. _%player_name% is supported without PlaceholderAPI._ |
| glow: | Boolean | false | true | Add enchantment glow to any item. |
| itemFlags: | List | none | - HIDE_ATTRIBUTES | Add itemFlags to your items to hide things like how much damage a sword deals or how much protection a piece of armor provides. |  
<br>

## Attribute activators:  
Below is the list of settings that affect the initialization of the actual attributes.  

| Activator | Type | Default | Description |
| :---: | :---: | :---: | :---: |
| walkable: | Boolean | false | Walkable determines whether or not the attributes can be activated by moving onto the item or not.<br>false = Can't move onto the position and can't activate attributes.<br>true = Attributes are activated by moving onto the item. If the player should not be allowed to actually move to the position; see move: in attributes. |
| click: | Boolean | false | Click determines whether or not the attributes can be activated by clicking on the item. This has to be set to `true` to work. Even items that are not walkable can be clicked with this setting. |  
<br>

## Attributes:  
Attributes can be set in any order for an item. They are sorted internally and executed in the right order. They are executed in the same order as shown here. The next section visually shows the order of execution and how they work together.

* **permission:**  
Set a permission the player has to have to be able to execute the rest of the attributes. If the player does not have the permission the players move will be denied.
  * Type: String
  * Example: `permission: prointerface.move`<br><br>

* **permissions:**  
Set multiple required permissions a player needs to have. If the player is missing any of the permissions they will be denied the move and none of the following attributes are executed.
  * Type: List
  * Example: `permissions:`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- prointerface.move`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- prointerface.close`<br><br>

* **illegalPermission:**  
Set a permission the player can't have to be able to execute the rest of the attributes. If the player does have the permission the players move will be denied.
  * Type: String
  * Example: `permission: prointerface.illegal`<br><br>

* **illegalPermissions:**  
Set multiple illegal permissions a player can't have. If the player has any of the permissions they will be denied the move and none of the following attributes are executed.
  * Type: List
  * Example: `permissions:`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- prointerface.illegal`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- prointerface.random`<br><br>

* **cost:**  
Add a price to an item. The money will be deducted once the player moves or clicks on the item. Use dots for decimal, not commas. **Vault is required for this attribute.** If the plugin cannot find the vault plugin and a `cost:` attribute has been specified, the plugin will deny the move. This also applies to invalid input values. This is due to the fact that if a `cost:` has been set the action presumably has some value attached to it and should not be free. You will be notified in the console if any error should occur. If teleport attribute is present and it fails due to a configuration error the balance taken is returned.
  * Type: Double
  * Example: `cost: 500.30`<br><br>

* **move:**  
As mentioned above you have to use `type: CLEAR` to be able to activate the attributes by moving to the location. By setting `move: false` you deny the move, but allow attributes to still be executed.
  * Type: Boolean
  * Default: true
  * Example: `move: false`<br><br>

* **sound:**  
Plays a sound once executed and optionally another sound if the player does not have a required permission, has an illegal permission, or can't pay.  
`<required>` and `[optional]`:  
sound: \<Enum>, [Volume], [Pitch] [| \<Enum>, [Volume], [Pitch]]<br><br>
Examples:
  * `sound: CLICK`
  * `sound: CLICK, 100, 33`
  * `sound: CLICK, 100, 33 | ANVIL_LAND, 100`
  * `sound: CLICK | ANVIL_LAND`<br><br>
Volume ranges from 0 - 100. Above 100 = 100.  
Pitch ranges from 0 - 100. 33 is the default pitch. Setting it lower will play the sound slower and setting it higher will play the sound faster. (_The pitch is calculated internally to change the pitch range from 0.5-2.0 to 0-100_)  
The `|` symbol divides the two sounds. The sound to the left plays if you have the requirements, and the sound to right plays if you don't.<br><br>

* **message:**  
Send a message. Messages supports colorcodes, symbols, and placeholders.  
Valid placeholders that come with the plugin: %prefix% & %player_name%.  
PlacerholderAPI is supported in messages if you have the plugin.
  * Type: String
  * Example: `message: &aHi %player_name%!`<br><br>

* **messages:**  
Send multiple messages. Supports the same stuff as `message:`
  * Type: List
  * Example: `messages:`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- '&aHi there,'.move`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- '&e%player_name%!'`<br><br>

* **toggle:**  
Use this to toggle a setting. Currently, you can toggle:  
  1:&nbsp;&nbsp; Sound: `s` or `sound`  
  2:&nbsp;&nbsp; Players: `p` or `players`<br>
  * Type: String
  * Example: `toggle: players`<br><br>

* **teleport:**  
This is a very awesome attribute. It allows you to move to different locations on the same map or even other maps! That being said, the teleport option has to be used carefully. You can't teleport to non-existing maps, though you can teleport to locations not accessible by "walking" there. You can also teleport outside the array; this does not break anything but places you in the void where you can't move.  
When teleporting you can use both coordinates and spawn if set for the map.
  * Type: String
  * Examples:
    * `teleport: Main[2][2]`
    * `teleport: Main[Spawn]`<br><br>
Teleporting ontop of an item containing attributes does NOT activate them. You can safely teleport on top of another teleporter without starting an infinite teleportation loop. The map name is the name of the maps file. E.g Main.yml has the name Main.<br><br>

* **commands:**  
Commands are another awesome attribute that can be heavily customized. Execute commands as console or player, queue commands or close the window. Commands support %player_name% regardless, though commands also support placeholders from PlacerholderAPI if enabled.
  * Type: List
  * Example:
`commands:`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- 'q: true, c: true /give %player_name% diamond 1'`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- 'p: true /craft'`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`- '/eco give %player_name% 1000'`<br><br>
The example above uses what i call command modifiers. Modifiers can be used in any order as long as they are comma seperated and a `/` is used before the command. There are three differet modifiers:
  * `q:` or `queue:` - Queues a command until the inventory is manually closed. Default: false
  * `c:` or `close:` - Closes the inventory _before_ executing the command. Default: false
  * `p:` or `player:` - Execute the command as the player or console. Default: false (false = console)
_They are handled in the order shown above regardless of how you order them._<br><br>
In the example above the first command is queued due to the `q: true` being present, then the inventory is closed (`c: true`), and finally, the command is executed as console due to no `p:` modifier present. Then the second command is executed as the player due to the `p: true` being present. This means that the command executed is treated the same way as if the player typed it. Therefore, it is subject to the player's permissions. Lastly, the player is given 1000$.<br><br>
**Tips**:
  * If `c: true` is used in a command, queued commands afterward will be executed pretty much immediately.
  * Do **NOT** execute commands that open inventories that also saves a players inventory! This will most definitely result in lost inventories! You can, however, use it for commands like `'p: true /craft'` since this does not save the players inventory.
  * If you are giving a player an item with `/give %player_name% <item> [amount]` then you have to either `q: true` the command or `q: true` and `c: true`. If you do not do this, the player will receive the item in the ProInterface inventory and they will lose it when they close the inventory.<br><br>

* **close:**  
Simply closes the inventory if set to true.
  * Type: Boolean
  * Example: `close: true` <br><br>

This sums up the currently available attributes. Please check out the flowchart below which explains the order of attribute execution.<br><br>

## Order of attribute execution:  
Below is a visual representation of how and in which order attributes are executed and how they work together. As mentioned above you can set your settings, activators, and attributes in any order you want. They are handled, sorted, and ordered internally and will always follow the right execution order.  
![](https://i.imgur.com/x6TOXdh.png)<br><br>

## Item configuration examples:
* **Simplest item configuration:**  
![](https://i.imgur.com/xsxrSZX.png)<br><br>
* **One time only item:**  
![](https://i.imgur.com/29C39o5.png)  
You can only use this item once. By giving the illegal permission the first time you use the item, you forbid the player from ever using the item again. At least until the permission is removed again.<br><br>
* **Permission barrier**  
![](https://i.imgur.com/83Vrux5.png)  
Only players who have the `prointerface.vip` permission can pass this item and access the awesome stuff behind the barrier. _Remember if an item has the click option players can still "reach" into the area._<br><br>


_If anything is still unclear send me a message on Spigot or join the discord server [here](https://discordapp.com/invite/8YVeFHe)._