# Default sub commands

The sub commands are prefixed by the game command. For example snake has game command "/sc" so that displaying arenas list becomes "/sc list".

Please read the [Games wikipage](Games) for details on the common minigames.

The permissions you Need for command execution are prefixed by "uber permission". See the [Permissions wikipage](Permissions) for details.

## Administration Sub commands 

Sub-Command | Permission | Description
--------|--------|-----------
help|-|Shows the help
setmainlobby|setup|Sets the main lobby (join signs are here)
setspawn [arena]|setup|Sets the player spawn. Will always create a new spawn location. Delete an existing location before to overwrite it.
removespawn [arena] [index]|setup|Removes a spawn at given index (e.g. you have two spawns and want to remove the second one, use 1 as index)
setlobby [arena]|setup|Sets the waiting lobby
setlobbybounds [arena] [low/high]|setup|Optionally set lobby boundaries
setbounds [arena] [low/high]|setup|Sets the arena boundaries
setmaxplayers [arena] [amount]|setup|Sets maximum allowed players per match
setminplayers [arena] [amount]|setup|Sets minimum players to start a match automatically
setenabled [arena] [true/false]|setup|If set to false players won't be able to join the arena (good for maintenance)
savearena [arena]|setup|Saves the arena
setarenavip [arena] [true/false]|setup|Sets the arena vip only or not
start [arena]|start|Force-start the arena
stop [arena]|stop|Force-stop the arena
stopall|stop|Stops all arenas of this game
removearena [arena]|setup|Deletes an Arena (CANNOT BE UNDONE)
setshowscoreboard [arena] [true/false]|setup|Sets whether to show scoreboard in the arena or not
reset [arena]|reset|Force-reset the Arena (maybe helpful after server crashes; will be done automatically after each match)
setauthor [arena] [author]|setup|Sets the author of the map (will be displayed at each join in the arena)
setdescription [arena] [description]|setup|Sets the description of the map (will be displayed at each join in the arena)
reload|setup|Reloads all configs/arenas for this game (unsaved changes will be reverted)
setspecspawn [arena]|setup|Optionally set a spectator spawn
setspecbounds [arena] [low/high]|setup|Optionally set extra spectator boundaries (if you don't want spectators to use the default ones)
join [arena] [player]|adminjoin|Let given player join given arena. This command may be useful for admins or support. Users that want to join the same arena should always use the party system.
leave [Player]|kickplayer|Let player leave an arena. This command is only useful for admins or support. Users itself can always leave by using this command without any arguments.
setkit [kit] [player]|adminkit|Let given player use the given kit. This command may be useful for admins or support.
spectate [Player]|adminspectate|Let player leave an Arena and spectate the game. This command is only useful for admins or support. Users itself can sepctate by using this command without any arguments.
sethologram|setup|Adds a new hologram at player location.
listholograms|setup|Lists all holograms.
removehologram|setup|Removes the hologram at given player location

## User sub commands 

Sub-Command | Permission | Description
--------|--------|-----------
join [arena]|-|Joins arena with given name and waits for a starting game. If you do not specify the arena name it will be chosen random.
leave|-|leave the current arena
list|-|Lists all arenas
leaderboards|-|Shows Points/wins leaderboards (first 10 wins)
leaderboards [count]|-|Shows Points/wins leaderboards (first xx wins)
leaderboards [wins/losses] [count]|-|Shows Points/wins leaderboards (first xx wins or losses)
lb|-|Alias for leaderboards
stats|-|Shows your statistics
setkit [kit]|-|Use the given kit
spectate [arena]|-|Leave the current match and spectate the Arena
shop [item]|-|Opens shop of given item. Should not be used directly. Instead use the shop GUI/ inventory.

## Developer sub commands

TODO

## Upcoming sub commands

Sub-Command | Permission | Description
--------|--------|-----------
setskull|setup|not yet fully implemented
spectate|-|Leave the current match and spectate the current arena

## Depredated sub commands

Sub-Command | Replacement
-----|-----
setvip|setarenavip
save|savearena
top|leaderboards