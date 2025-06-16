### What is Multipaper made of?
MultiPaper replaces a Spigot or Paper server (or any fork of Bukkit for that matter). It is a fork of Pufferfish, with optimisations from both Airplane too, together this base gives you the best possible performance, whilst still being compatible with the Bukkit plugin ecosystem.

### What is Multipaper Master?
Multipaper Master is a proxy & database which communicates between the shard servers and provides the service upon which these servers sync their data and send their packets by. Each MultiPaper server connects to one Master to allow data to be updated in real time between them. If a player on server A attacks another player on server B, server A will send that data straight to server B for server B to damage the player and apply any knockback.

### How they work together
The MultiPaper servers also tick the blocks and entities in each loaded chunk. However, time would speed up if multiple servers ticked the same chunk at the same time. Thus, the servers coordinate with the Master server to ensure that each chunk is only ticked by a single server at once, it also accommodates the switching of chunk ownership.

![~~Pyramid Scheme~~ How Multipaper Works](https://github.com/PureGero/MultiPaper/blob/main/assets/multipaper-diagram.jpg)