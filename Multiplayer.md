**ProInterface** contains an awesome feature. Not only can you walk around in the inventory with your own player head present, but you can also see other players as they venture around the maps. How this work and how it has been optimized to affect performance as little as possible is explained [here](https://github.com/Benz56/ProInterface/wiki/Performance).  

Your own head will always have priority over other players heads. If you stand in the same spot as another player your head is on-top in your inventory, and their head is on-top in their inventory. If too many players are present you can always toggle them off. (_Only if this option hasn't been removed by the configurator_)<br><br>

## MySQL. Do I need it?
MySQL is only required if you want players' position to remain the same across servers, (E.g. BungeeCord) and allow them to see each other across servers in the maps. **If you use this option, make sure that all maps, items, buttons, controls are 100% identical!**