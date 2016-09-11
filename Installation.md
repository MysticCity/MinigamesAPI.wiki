## 1. Download plugin jars

The minigames releases can be downloaded from [Spigot](https://www.spigotmc.org/resources/minigameslib.23844/).
You will find the latest development builds as well as releases in [Nexus](http://nexus.xworlds.eu/nexus/content/groups/mce/com/github/MCE-Plugins/Minigames-All/)

* [Latest release of MinigamesLib.jar](http://nexus.xworlds.eu/nexus/service/local/artifact/maven/redirect?r=mce-releases&g=com.github.MCE-Plugins&a=MinigamesLib&v=LATEST)
* [Latest snapshot of MinigamesLib.jar](http://nexus.xworlds.eu/nexus/service/local/artifact/maven/redirect?r=mce-snapshots&g=com.github.MCE-Plugins&a=MinigamesLib&v=LATEST)
* [Latest release of Minigames-all.zip](http://nexus.xworlds.eu/nexus/service/local/artifact/maven/redirect?r=mce-releases&g=com.github.MCE-Plugins&a=Minigames-All&v=LATEST&p=zip&c=bin)
* [Latest snapshot of Minigames-all.zip](http://nexus.xworlds.eu/nexus/service/local/artifact/maven/redirect?r=mce-snapshots&g=com.github.MCE-Plugins&a=Minigames-All&v=LATEST&p=zip&c=bin)

For each minigame you will need at least the MinigamesLib-*.jar and the minigame jar itself. Within the minigames-all Archive from the nexus link above you will find all the games.


## 2. Installation

Put the jar files into the server's plugin Folder.

The minigames are working without additional setup. However you may need some additional setup for some of the features (f.e. mysql database setup).

NOTICE: If you get the error "UnsupportedClassVersionError" (https://github.com/MysticCity/MinigamesAPI/issues/98) your java is too old. please upgrade to at least java 8


## 3. Commands

The minigames lib plugin is controlled by console command /mglib
The minigames have their own command, f.e. Snake-Challenge is controlled by console command /sc

