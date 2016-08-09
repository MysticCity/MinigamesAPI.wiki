# Minigames-API permissions

Permission path | Useful for | old path | Description
--------|-----------|-----------|-----------
minigames.core.kits.*|Players|minigames.kits.*|Permissions for the kits with given name. NOTICE: Existing installations of the games read the permission from classes.yml from property "config.kits.[Name].permission_node". In future versions the behaviour of this property will change. See https://github.com/MysticCity/MinigamesAPI/issues/88 for details.
minigames.core.guns.*|Players|minigames.guns.*|Permissions for the guns with given name. NOTICE: Existing installations of the games read the permission from guns.yml from property "config.guns.[Name].permission_node". In future versions the behaviour of this property will change. See https://github.com/MysticCity/MinigamesAPI/issues/87 for details.
minigames.core.shop_items.*|Players|minigames.shop_item.*|Permissions for the shop items with given name. NOTICE: Existing installations of the games read the permission from shop.yml from property "config.shop_items.[Name].permission_node". In future versions the behaviour of this property will change. See https://github.com/MysticCity/MinigamesAPI/issues/89 for details.
minigames.[game].*|-|[game].*|The permissions for the game with given name.
minigames.[game].arenas.[arena].*|-|arenas.[arena]|The permissions for the given game arena.
minigames.core.sign|Admins|mgapi.sign|Permission to place arena signs
minigames.core.start|Support/Players|mgapi.sign|Permission to force arena match start (/start command)
minigames.core.party|Players|mgapi.sign|Permission for the party command (/party command)

## Available game permissions

Permission| Useful for |Description
--------|-------------|--------------
minigames.[game].reload|Admins/Support|Reload game configuration
minigames.[game].adminjoin|Admins/Support|Force players to join an arena
minigames.[game].kickplayer|Admins/Support|Kicks a Player off arena
minigames.[game].setup|Admins|Game/ arena setup
minigames.[game].reset|Admins/Support|Reset an arena
minigames.[game].adminkit|Admins/Support|Force players to use given kit
minigames.[game].adminspectate|Admins/Support|Force players to lose a game/ join spectation mode
minigames.[game].start|Admins/Support|Start an arena
minigames.[game].stop|Admins/Support|Stop a match

## Available arena permissions

Permission| Useful for | Description
--------|-------|-------------
minigames.[game].arenas.[arena].vip|Players|Player with this right is a vip on given Arena. In future versions the behaviour of this property will change. See https://github.com/MysticCity/MinigamesAPI/issues/90 for details.

## Customization

You can customize the permission strings. This can be useful if the permission strings conflicts with other minigame libraries.

Config path|Default|Description
--------|-------|-------------
config.permissions_prefix|minigames.core|Prefix for all core permissions
config.permissions_kits_prefix|minigames.core.kits|Prefix for the core kit permissions
config.permissions_gun_prefix|minigames.core.guns|Prefix for the core gun permissions
config.permissions_shop_prefix|minigames.core.shopitems|Prefix for the core shop item permissions
config.permissions_game_prefix|minigames.|Prefix to build the game and arena permissions


