# MinigamesLib - Bungeecord support

You can use MinigamesLib to create join and specator signs on server #1 and let the arena be on server #2.

In the following example we will use the server name "Lobby" for a server containing some signs. The server "Arena" is the server name where your minigames are located.

## Installation

You will only need MinigamesLib.jar on your Lobby server. The Minigames itself are only needed on the Arena server.

## Creating join signs

You can create signs containing the following lines (example for snake):

> mglib

> Snake

> snaketest

> Arena

The third line contains the arena name and the last name the bungee server name. That's it. The sign will try to teleport players to the arena server and let them join the arena.

## Creating spectator signs

You can create signs containing the following lines (example for snake):

> mglibspec

> Snake

> snaketest

> Arena

The third line contains the arena name and the last name the bungee server name. That's it. The sign will try to teleport players to the arena server and let them spectate the arena.

## Teleporting after match

MinigamesLib does not yet support to directly teleport players back to the lobby server.

But there is a workaround. In Arenas.yml you will find an entry "config.leave_command". This command is executed for each player leaving the arena. You can simply set it to "server Lobby" so the Players invoke the bungeecord server command directly after leaving.

## Limitations

The signs currently do not support teams.
