This page addresses a few of the major optimizations that have been made to make **Pro Interface** run as smooth as possible. Generally, **PI** has been optimized to impact server performance as little as possible no matter how large your maps are, how many items you have, running flat file or MySQL etc. If you have further questions or think something regarding performance is missing on this page; please refer to the last line on this page.

_N.B. Some of the explanations are a bit technical for someone who has no coding experience at all._  
<br>

# Multiplayer:
Multiplayer is one of the unique aspects of **ProInterface**. This has been heavily optimized to avoid unnecessary stress on the server and provide a seamless/smooth gameplay.  

### How it works:
Whenever a player moves, a number of _Affected Players_ is calculated. Affected players are players whose position is in the moving player's inventory or on the boundary. The boundary is the locations around the GUI. In other words; a `11x8` area is checked around the player. The boundary is included to make sure players enter and leave inventories correctly. If the player's inventory isn't updated when a player exits another inventory (_moves to the boundary_) their head would be left in the other player's inventory until they move again.  
![](https://i.imgur.com/j6JQ3Vs.png)  
Of course, for /pi reload inventories are re-rendered globally/for everyone. This has been done to update any changes that might have been made in the configurations without the players' having to move or reopen their inventory.<br><br>

# Configurations:
Depending on how many items, maps, buttons etc. you have configured and your servers specifications you might experience that the plugin will take a few seconds to load. This is due to the fact that all configurations are loaded upon start/restart/reload/pi reload/reboot and then saved internally. This has been done to avoid having to read the files at least 54 times whenever you move just one time! Having just 10 players move one time simultaneously would require the plugin to read the files at least 540 times; if they are in update range of each other that number surpasses at least 1000+ times! As a result of saving them during initialization **PI** only has to read each configuration _once_ which increases overall performance, lowers the overall stress on the server, and creates a seamless experience.<br><br>

# MySQL Performance:
Since **Pro Interface** constantly has to write and read from a data source (positions, settings etc.) MySQL can really lag your server if accessed directly every time. This has been thought of. The only times MySQL accesses the database synchronously is when a player opens their **PI** inventory for the first time after joining/reload. The data is then saved internally and **PI** no longer has to access the database again for that player.  

The data is saved asynchronously (meaning no strain on the server at all) to the database when the player disconnects or saved for all players (who have used **PI**) when the server is stopped/reloaded/restarted.  

Editing the database once running is not advised but is possible. As stated above the data is grabbed and saved once meaning the database might not be up to date with the latest data since it is saved in the plugin until reload.  
Known effects:  

| Action | Effect |
| :---: | :---: |
| Editing a value for a saved player. | The edited value is simply overwritten once the player is saved meaning this has _no_ effect at all. |
| Editing a value for a non-saved player. | Should be ok. Though you cannot be sure the player isn't saved. If they are; the effect stated above is the resulting effect. |
| Deleting a saved player manually in the database. | Has no effect on the player until reload/restart. When they open the map after reload/restart a new row is simply created for that player at the default position in Main. |
| Adding a non-existing player manually to the database | As long as valid values are set it should be ok. |  
<br>
<br>  


_If anything is still unclear send me a message on Spigot or on discord: **Benz56#4684**_