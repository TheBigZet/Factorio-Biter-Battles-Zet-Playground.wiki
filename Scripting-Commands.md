# Conventions used on this page
* `player` - A variable holding reference to `LuaPlayer` of specific player.
* `force` - A variable holding reference to  `LuaForce` of specific force.
# Basics
##  /c
Execute custom lua script. Prints the command itself in the chat.

##  /sc
Execute custom lua script. Leaves no trace in the chat for regular players. Admins will still see it.

##  variables
Create a variable. It is reccomended to keep variables local to the scope of the command:\
`/c local var = 7`\
`/c local player = game.get_player("TheBigZet")`

## Loops
Loops are used to iterate over a data set (table, array), and do something with each value.\
Usage:
```
/c
-- Print name and index of each player
for index, player in pairs(game.players) do
 game.print(player.name .. " has index " .. index)
end

--Print numbers 1 2 3 4 5
for i = 1, 5, 1 do
 game.print(i)
end
```
##  Player
`LuaPlayer` is a lua object holding information about a player. Keep in mind that `player` doesn't not equal `character`. See [Factorio docs - LuaPlayer](https://lua-api.factorio.com/stable/classes/LuaPlayer.html)\
Usage:
```
/c 
local player = game.get_player("PlayerName") - Get single player from his username.
local player = game.player - The player executing the command (YOU).
local players = game.players - List of players that ever connected to the server.
local players = game.connected_players - List of players currently connected to the server.
local players = force.players - List of this force players, online or offline.
local players = force.connected_players - List of this force connected players.
local player_name = player.name - Name of the player
```

##  Force
`LuaForce` is a lua object holding information about a force. See [Factorio docs - LuaForce](https://lua-api.factorio.com/stable/classes/LuaForce.html)\
Usage:
```
/c 
local force = game.forces["north"]
local force = game.forces["south"]
local force = game.forces["spectator"]
local force = game.forces["south-biters"]
```

##  print
Write a message to chat.\
Usage:
```
/c 
game.print("Global message")
force.print("Message visible only for the players belonging to the given force")
player.print("Message visible only for the given player.")
```

# Player manipulation
##  /trust
Promote player to trusted, enabling various potentially harmful actions, e.g. landfilling, blueprinting.\
Usage:\
`/trust PlayerName`

##  /untrust
Remove trusted privileges from player.\
Usage:\
`/untrust PlayerName`