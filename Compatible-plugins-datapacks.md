# Welcome to the MultiPaper wiki!

Here is the list of plugins that have been tested, made or modified by the community.

**WARNING: If some plugins are not listed, it doesn't mean they aren't compatible, they just have yet to be tested. Feel free to test them and send the feedback on [Discord](https://discord.gg/FvyCKbsbMf) in the "compatible-plugins" channel.**

## Plugins:

### Plugins designed specifically for MultiPaper

- [InvSee](https://github.com/MultiPaper/invsee/releases)

### Plugins modified to work with MultiPaper
- [GriefPrevention](https://github.com/Paul19988/GriefPrevention)    / Notes: Enable MySQL settings in config.
- [NametagEdit](https://github.com/Paul19988/NametagEdit/releases) (Warning: use MySQL rather than yml)
- [EssentialsX](https://github.com/CritterzNFT/Essentials) / Notes: Ensure you sync plugins/Essentials/userdata in real time as it may make some extra commands work, but it may also break some features of EssentialsMysqlStorage

### Compatible


- [Chunky](https://www.spigotmc.org/resources/chunky.81534/)
- [Dynmap](https://www.spigotmc.org/resources/dynmap%C2%AE.274/)      / Notes: Install the Dynmap plugin on all servers. Add plugins/dynmap to filesToSyncInRealTime in multipaper.yml to sync the plugin data between servers.   / Warning:  Rendering and live updates of blocks on the map works. Other features untested 
- [GemsEconomy Remake](https://www.spigotmc.org/resources/gemseconomy-remake-unofficial-fork-1-18-ready.95658/)     / Notes: Enable MySQL on config.
- [HuskTowns](https://www.spigotmc.org/resources/husktowns-1-16-1-17-1-18-super-intuitive-and-cross-server-compatible-towny-style-protection.92672/)     / Notes: Turn BungeeCord mode on in config.yml and set the storage to MySQL. Make sure to also run a Redis database   / Warning:  Some features might not work.
- [LastLife](https://www.spigotmc.org/resources/last-life.91586/)    / Note: Recommended enable sync on config
- [Plasmo Voice](https://www.spigotmc.org/resources/plasmo-voice-server.91064/)    / Notes:  Just put it in every shard (and give every server in the Plasmo Voice config a unique port) 
- [SafariNet](https://www.spigotmc.org/resources/%E2%9C%85-safarinet-premium-mob-catcher-plugin.9732/)
- [Squaremap](https://github.com/jpenilla/squaremap)    / Notes: Install the squaremap plugin on all servers. Add plugins/squaremap/web/tiles to filesToSyncInRealTime in multipaper.yml to sync the tiles between servers. Warning: /squaremap fullrender doesn't work. Use /squaremap radiusrender instead.
- [Themis Anticheat](https://spigotmc.org/resources/themis-anti-cheat-1-17-1-18-bedrock-support-paper-compatibility-free-optimized.90766/)   / Notes: Maybe player Language detection don't work.
- [WorldEdit](https://dev.bukkit.org/projects/worldedit)
- [WorldGuard](https://dev.bukkit.org/projects/worldguard)   / Warning: You need to install the syncer plugin [HERE](https://github.com/MultiPaper/worldguard-syncer) alongside WorldGuard
- [XConomy](https://www.spigotmc.org/resources/xconomy.75669/)     / Notes: You need an external MySQL server to have economy synced
- [LuckPerms](https://luckperms.net/)
- [BetterRTP](https://www.spigotmc.org/resources/betterrtp-random-wild-teleport.36081/)
- [ServerListPlus](https://www.spigotmc.org/resources/serverlistplus.241/) / Notes: Must be installed on a proxy; you need `protocolize-bungeecord.jar`.
- [TabList](https://github.com/xymb-endcrystalme/TabList/releases)
- [CoreProtect](https://www.spigotmc.org/resources/coreprotect.8631/) / Notes: Add `database-lock: false` to the config.yml and enable MySQL.
- [AntiRedstoneClock](https://www.spigotmc.org/resources/antiredstoneclock-worldguard-plotsquard-support-1-8-1-17.18557/)
- [MultiPaperPlaceholders](https://api.extendedclip.com/expansions/multipaperplaceholders/)
- [AsyncRTP](https://github.com/zekepari/AsyncRTP/releases)

### Plugins that are not compatible




## Datapacks:
Most datapacks should work with Multipaper by default, you will however have to place them in every shard, and sync the configurations -- if the datapack has one.

### DataPack designed specifically for MultiPaper

 - N/A
### Compatible
- [VanillaTweaks Armour Statues datapack](https://vanillatweaks.net/picker/datapacks/)   / Note: Just put it in every shard


### Datapack that are not compatible

- N/A
