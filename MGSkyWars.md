# MGSkyWars for Minigames-API

## How to Play

In this game all you have to do is survive.

You start with some tooling to gather resources and to hurt your enemies. You can build up a base and hide or you can attack.

## Items

If you interact with chests you will get a random item set.

## Classes

SkyWars has three pre-defines kits:
* default (Players gets a bow, an arrow and a wooden pickaxe)
* pro (Player gets a stone sword, a stone shovel, a bow and an arrow)
* extra_life (Player gets an ink sack, a stone sword, a stone shovel, a bow and an arrow). This kit gains an extra life too.

## Commands

All commands are prefixed with "/sw"

See [Default-Sub-Commands](Default-Sub-Commands]

### (Administrators) Arena Setup

There is no special setup needed.

However the spawn points won't be created at your characters location. Instead the plugin creates a Dragon egg inside your invenory. Using it on the ground inside your arena will create a spawn point and above it some glass Cage where the players are teleported before starting.

Your arena bounds should be very big or instead create some arena within the sky. You must ensure the players cannot run outside the arena. Keep in mind that they can break blocks so placing some bedrocks on the bottom of your arena can be useful.

## Signs

The game is internally called "skywars".

All Signs have to use "skywars" as minigame name.

## Configuration files

File | Path | Default Value | Description
--------|--------|-----------|-------------
config.yml|config.spawn_glass_blocks|true|if set to True the game spawns a class cage above the spawns.
chests.yml|config.enabled|true|True to enable gathering random items from chests
chests.yml|config.chests|-|The chests configuration, see description below

### chests.yml in Details

TODO