**ProInterface** only has a few commands and permissions. The main part of the permissions is created by you as you configure/customize the plugin. This page provides a guide on what each command does and its cognate permission.<br><br>

### Commands:
All commands have hover and click events in-game. (`/pg help`)  
All commands can be used as player and through the console.  
`<required>`, `[optional]`  

| Command | Permission | Description |
| :---: | :---: | :---: |
|  | `prointerface.cmd` | This is the base permission for all commands. On its own, it only changes the message from `noCommands:` to `noPermission:` if the players has insufficient permissions. _Mainly used to hide the plugin_.<br>One must have this permission in conjunction with the other command permissions. E.g. if the player has `prointerface.cmd.help` but not this permission they won't be able to use the `/pi help` command. |
| `/pi help [player]` | `prointerface.cmd.help` | Open the help page containing all commands and their usage. |
| `/pi open [player] [map] [coords]` | `prointerface.cmd.open` | Open your own map or for another player.<br><br>You can also open the map at a set position. This also requires:<br>* `prointerface.cmd.set`<br>* `prointerface.cmd.others` |
| `/pi delete <player>` | `prointerface.cmd.delete` | Delete a players data section in `userdata.yml` or the MySQL database if enabled. |
| `/pi set <player> <map> <coords>` | `prointerface.cmd.set` | Set/change a players position on the map. Examples are provided in the hover text in-game. _This can be done whether or not the player has the map open. The map will re-render for the player if they have it open._ |
| `/pi reload` | `prointerface.cmd.reload` | Reload all configuration files. The reload command also re-renders all open maps meaning that the map is updated real-time with your latest changes. You do not have to close and re-open the map for your changes to take effect! This allows for super fast and easy configuration changes. |  
<br>  

### Other Permissions:
| Permission | Usage|
| :---: | :---: |
| `prointerface.cmd` | Base permission for any command. If the player does not have this permission the plugin will appear non-existent if the `noCommands:` message has not been changed. |
| `prointerface.cmd.others` | Permission to use any of the optional [player] arguments. Using the [player] argument will execute the command for the designated player. The command is executed for the player as the console, therefore they do not need the permission. |  
<br>  

### Default User Permissions (Example):
* `prointerface.cmd`
* `prointerface.cmd.help`
* `prointerface.cmd.open`