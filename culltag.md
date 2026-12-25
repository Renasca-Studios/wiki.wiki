# CullTag

Behind a stone wall, your name disappears. Behind a glass window, it stays visible. CullTag checks the line from each viewer's eyes to the floating name. A low wall can hide your face while leaving your name in view.

**Default range is 64 blocks.** If you already have a config, set `max_distance=64` and run `/culltag reload` to use the full range. Visible names on mobs and armor stands count too.

> **Private preview for Minecraft 26.3 (Goobers settings)**
>
> On Goobers, CullTag checks names every three ticks within the same 64-block range. [Server settings](https://github.com/Renasca-Studios/wiki/wiki/culltag-configuration)

## Installation

Install **CullTag 1.1.5** and [Fabric API](https://modrinth.com/mod/fabric-api) on a dedicated server. Use Java 25+ and Fabric Loader 0.20.1+. Players can join with vanilla clients. [Passable Foliage](https://github.com/Renasca-Studios/wiki/wiki/culltag-compatibility) is incompatible.

| Minecraft | Modrinth | CurseForge |
| --- | --- | --- |
| 26.3 | [26.3 build](https://modrinth.com/mod/culltag/version/7HwWNRkZ) | [26.3 file](https://www.curseforge.com/minecraft/mc-mods/culltag/files/10461694) |
| 26.4 and 26.4.1 | [26.4 build](https://modrinth.com/mod/culltag/version/mGu2FkpN) | [26.4 file](https://www.curseforge.com/minecraft/mc-mods/culltag/files/10480661) |

Want raid markers without player dots? [Hide player waypoints](https://github.com/Renasca-Studios/wiki/wiki/culltag-configuration#keep-raid-markers-while-hiding-players) and leave the locator bar on.

## Try it

Stand ten blocks apart. Have one player walk behind a solid wall tall enough to cover the name. Break a block along the sightline to the name. At 20 TPS, the next check takes up to half a second.

[Settings and transparent blocks](https://github.com/Renasca-Studios/wiki/wiki/culltag-configuration) | [Commands](https://github.com/Renasca-Studios/wiki/wiki/culltag-commands) | [How it works](https://github.com/Renasca-Studios/wiki/wiki/culltag-how-it-works) | [Troubleshooting](https://github.com/Renasca-Studios/wiki/wiki/culltag-troubleshooting)

[View on the website](https://renasca-studios.github.io/wiki/culltag/) | [CullTag](https://github.com/Renasca-Studios/wiki/wiki/culltag)
