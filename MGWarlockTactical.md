# MGWarlockTactical for Minigames-API

## How to play

Survive on a decreasing platform (circle) and use your grenades and guns to push others down to fall.

There no actual winner but for each kill (being the last damager before the player dies) you get a reward.

## Items

There are no special boost items

## Classes

The Default class gives you a fire charge.

The Iron class gives you an ender pearl and two fire charges.

The Diamond class gives you two ender Pearls and three fire charges.

## Commands

All commands are prefixed with "/wlt"

See [Default-Sub-Commands](Default-Sub-Commands)

### (Administrators) Arena Setup

There is no special setup needed.

However the platform itself should be in the sky. No Special blocks needed. simply create a single spawn points whereever you like.

The arena bounds should be at least 4 blocks above and below the platform. See configuration for the platform size. See configuration to increase/ decrease platform size.

The platform is created as a circle around the first spawn. So the spawn will always be the center of the platform.

## Signs

The game is internally called "WarlockTactic".

All signs have to use "WarlockTactic" as minigame name.

## Configuration files

File | Path | Default Value | Description
--------|--------|-----------|-------------
config.yml|config.global_arenas_size|30|The radius of the generated platform in blocks.
