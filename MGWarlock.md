# MGWarlock for Minigames-API

## How to play

Survive on a decreasing platform (circle) and use your grenades and guns to push others down to fall.

## Items

There are no special boost items

## Classes

The Default class gives you a stone hoe and a fire charge.

The Pro class gives you an iron hoe and two fire charges.

The Diamond class gives you a diamond hoe and three fire charges.

## Commands

All commands are prefixed with "/wl"

See [Default-Sub-Commands](Default-Sub-Commands)

### (Administrators) Arena Setup

There is no special setup needed.

However the platform itself should be in the sky. No Special blocks needed. simply create a single spawn points whereever you like.

The arena bounds should be at least 4 blocks above and below the platform. See configuration for the platform size. See configuration to increase/ decrease platform size.

The platform is created as a circle around the first spawn. So the spawn will always be the center of the platform.

## Signs

The game is internally called "Warlock".

All signs have to use "Warlock" as minigame name.

## Configuration files

File | Path | Default Value | Description
--------|--------|-----------|-------------
config.yml|config.global_arenas_size|30|The radius of the generated platform in blocks.
config.yml|config.bombs_blocks_damage|true|True to let fireball explosions break blocks.
arenas.yml|arenas.[Name].outer_circle_block_id|174|The platform material while being removed. Defaults to packed ice (#174).