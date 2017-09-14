This Minetest Mod adds events for pressing, holding and releasing a key/mousebutton.  
  
# API:  
## controls.register_on_press  
### Syntax:  
`controls.register_on_press(function(player, key))`  
### Description:  
Register a callback to be called when a player press a key or mousebutton  
* player - ObjectRef  
* key - string (can be "jump", "right", "left", "LMB", "RMB", "sneak", "aux1", "down" or "up")  
### Example:
`controls.register_on_press(function(player, key)`  
` minetest.chat_send_all(player:get_player_name().." pressed the key "..key.."!"`)  
`end)`

## controls.register_on_hold  
### Syntax:  
`controls.register_on_hold(function(player, key, time))`  
### Description:  
Register a callback to be called when a player is holding a key or mousebutton  
* player - ObjectRef  
* key - string (can be "jump", "right", "left", "LMB", "RMB", "sneak", "aux1", "down" or "up") 
* time - number (time from press the button)  
### Example:
`controls.register_on_hold(function(player, key, time)`  
` minetest.chat_send_all(player:get_player_name().." is holding the key "..key.." for "..time.." seconds."`)  
`end)`

## controls.register_on_release  
### Syntax:  
`controls.register_on_release(function(player, key, time))`  
### Description:  
Register a callback to be called when a player release a key or mousebutton  
* player - ObjectRef  
* key - string (can be "jump", "right", "left", "LMB", "RMB", "sneak", "aux1", "down" or "up")  
* time - number (time from press the button)  
### Example:
`controls.register_on_release(function(player, key, time)`  
` minetest.chat_send_all(player:get_player_name().." released the key "..key.." after "..time.." seconds."`)  
`end)`