# MinigamesAPI-User-Guide

This guide assumes that there are arenas created by an administrator. If you want to learn how to create your own arenas you will have to read our [Admin-Guide](Admin-Guide).

## How to Play

This chapter describes how to join a game. It does not cover game rules for a specific minigame.

There are multiple ways to join your favorite minigame.

### Click a minigame sign

Your Administrator can create signs that are connected to the minigames.

![Join signs](https://raw.githubusercontent.com/MCE-Plugins/MinigamesAPI/master/wiki/images/join-signs.png)
This image shows some join signs. However this is the default layout. Administrators can customize the layout. If you do not find the join icons please ask the server administrator/ support and do not open an issue.
* green color means: you can join the game
* red color means: there is already a game in progress
* yellow color means: the current game was finished and the arena is restarting

Right clicking one of the join sign lets you join the waiting lobby of this game arena.

### Use the join command

A second way to join is to use the join command. In chat console simply type (example is for MGSnake):

> /sc join 

It will automatically let you join the next free waiting lobby.

If you add the name of the arena as an argument you can choose your favorite arena:

> /sc join snake1

### Party invites

The third way is specialized to play with your friends.

One player (called "leader1") has to create a party with following chat command by inviting the first friend (called "myfriend1"):

> /party invite myfriend1

Thus the player inviting the others becomes the party leader. The Player "myfriend1" can accept the invitation by entering the following chat command:

> /party accept leader1

Sub-Command | Description
--------|-----------
invite|Creates a new party and invites new players to existing party.
accept|Accepts an Invitation. This will leave the current party and disband your own party.
kick|Expulses a party member out of your party.
list|Lists the party members.
disband|Disband your party and expulse all invited party members.
leave|Leave the party you are member of.
help|Display some description/ help page.

The commands do not have an effect if you are already within a game waiting lobby. Changes on your party will only be respected for the next join.

The party leader can now use either the join command or right click the join sign to let your whole party join the same arena game.