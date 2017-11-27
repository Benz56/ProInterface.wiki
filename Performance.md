# Multiplayer:
Multiplayer is one of the unique aspects of **ProInterface**. This has been heavily optimized to avoid unnecessary stress on the server and provide a seamless/smooth gameplay.  

### How it works:
Whenever a player moves, a number of _Affected Players_ is calculated. Affected players are players whose position is in the moving player's inventory or on the boundary. The boundary is the locations around the GUI. In other words; a `11x8` area is checked around the player. The boundary is included to make sure players enter and leave inventories correctly. If the player's inventory isn't updated when a player exits another inventory (_moves to the boundary_) their head would be left in the other player's inventory until they move again.  
![](https://i.imgur.com/j6JQ3Vs.png)  
Of course, for /pi reload inventories are re-rendered globally/for everyone. This is done to update any changes that might have been done without the players' having to move or reopen their inventory.<br><br>

# Configurations:
Depending on how many items, maps, buttons etc. you have configured and your servers specifications you might experience that the plugin will take a few seconds to load. This is due to the fact that all configurations are loaded upon start/restart/reload/pi reload/reboot and then saved to multiple maps internally. This has been done to avoid having to read the files at least 54 times whenever you move just one time! Having just 10 players move one time simultaneously would require the plugin to read the files at least 540 times! Saving them during initialization increases performance and lowers the overall stress on the server.<br><br>

_If anything is still unclear send me a message on Spigot or on discord: **Benz56#4684**_