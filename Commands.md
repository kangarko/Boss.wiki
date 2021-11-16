![img](https://i.imgur.com/gFtIZE1.png)

This page covers all the available commands for Boss.

# How to Use Commands
To use commands, simply execute them via the console or the in-game chat. Many commands support additional parameters, see below. All commands support tab-completion.

* **[]** = optional arguments
* **<>** = required arguments

**TIP**: The short variant for **/boss** is **/b**.

> You can view the required permission directly within the error message when you attempt to execute a command you don't have access to.

> ![Permission](https://i.imgur.com/1hEj8Uq.png)


# Main Commands

![Boss Commands](https://i.imgur.com/smp4Djd.png)
![Boss Commands 2](https://i.imgur.com/2cs4vuR.png)

### Open the main plugin menu
* **Command**: /boss menu [boss] [player]
* **Usage**: Open the main GUI, optionally of the given Boss, and even for another plugin.

### Creating a new Boss
* **Command**: /boss new <entityType>
* **Usage**: Start creating a new boss from the given [Bukkit entity](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html), for example zombie or skeleton.

### Find spawned Bosses
* **Command**: /boss find <boss/*> [world]
* **Usage**: Locate (and teleport to) spawned Bosses on your server.

### Obtaining a Boss Spawn Egg
* **Command**: /boss egg <name>
* **Usage**: Type the name of the Boss for which you'd like to receive a Spawner Egg.

### Spawn a Boss manually (also works from console or with command block)
* **Command**: /boss spawn <world x y z> <boss, anotherBoss, .. OR random>
* **Usage**: Summon Bosses on your world at given coordinates. After coordinates, specify either one boss, multiple bosses separated by " " or random for a random boss.

### Kill existing Bosses
* **Command**: /boss butcher <radius/world/*> [boss]
* **Description**: Remove already spawned Bosses on your server.
* **Usage**: Specify either a radius of blocks around you to scan for mobs, or the world name, or * for all worlds. If you want, you can only remove specific Bosses by specifying their name at the end.

### Reload Boss
* **Command**: /boss reload
* **Description**: Reload the configuration. PLEASE keep in mind this may cause problems. We always recommend you restart your server completely.

### Remove a Boss
* **Command**: /boss remove <name>
* **Usage**: This will permanently remove a Boss from the plugin. Specify the Boss name to remove. NOTICE: Existing Bosses on your world will remain, unless you use the Butcher command BEFORE you remove the Boss.

### Tools
* **Command**: /boss tools
* **Description**: Opens a Tools menu where you find useful items you can use in-game for the Boss plugin.

### Biome
* **Command**: /boss biome
* **Description**: Utility tool to find out the biome you are in.

### Conversation
* **Command**: /boss conversation <message ...>
* **Description**: If for whatever reason you cannot reply to a server's conversation (when specifying a Boss' health, for example), use this command to reply.

### List commands
* **Command**: /boss list or /boss ?
* **Description**: Browse available commands.

### Permissions commands
* **Command**: /boss perms
* **Description**: Browse all plugin permissions.

### Debug commands
* **Command**: /boss debug
* **Description**: Compiles your config files into a ZIP. Useful for reporting bugs, you can upload this file from your Boss folder directly to GitHub so we can have a look at your setup and help you faster.

# Boss Regions
You can create custom regions *only* in which the Boss will spawn. You can read more about it in the Natural Spawning.

![Regions](https://i.imgur.com/T6ja26A.png)

### Creating a Region
* **Command**: /boss region new
* **Description**: Create a new region.
* **TIP**: Select the region first by the Region Tool (get it from /boss tools).

### Removing a Region
* **Command**: /boss region remove <name>
* **Description**: Remove an existing region permanently.

### Visualize a Region
* **Command**: /boss region view <name>
* **Description**: Render the cuboid arena as particles in the world, so you can find the region boundaries easily. This will disappear after a while automatically.

### Teleport to a Region
* **Command**: /boss region tp <name>
* **Description**: Teleport to the center of a Region. There is no warranty that the center of the region does not contain solid blocks, we recommend you use Creative mode so you don't get suffocated in that case.

### Open Region Menu
* **Command**: /boss region menu <name>
* **Description**: Opens region settings in a form of GUI for the given region.

### List Regions
* **Command**: /boss region list
* **Description**: Browse available regions in an interactive menu. Use your mouse in the chat to issue commands directly.