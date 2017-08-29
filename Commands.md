![img](https://i.imgur.com/gFtIZE1.png)

This page covers all the available commands for Boss.

# How to Use Commands
To use commands, simply execute them via the console or the in-game chat. Many commands support additional parameters, see below. All commands support tab-completion.

* **[]** = optional arguments
* **<>** = required arguments

**TIP**: The short variant for **/boss** is **/b**.

> You can view the required permission directly within the error message when you attempt to execute a command you don't have access to.

> ![Permission](https://i.imgur.com/U3hmBkn.png)


# Main Commands

![Boss Commands](https://i.imgur.com/peiapvQ.png)

### Creating a new Boss
* **Command**: /boss new <name> <type>
* **Usage**: Specify how the Boss should be named, and what kind of [Bukkit entity](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) it should be, for example zombie or skeleton.

### Obtaining a Boss Spawn Egg
* **Command**: /boss get <name>
* **Usage**: Type the name of the Boss for which you'd like to receive a Spawner Egg.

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

### List commands
* **Command**: /boss list or /boss ?
* **Description**: Browse available commands.


# Boss Regions
You can create custom regions *only* in which the Boss will spawn. You can read more about it in the Natural Spawning.

![Regions](https://i.imgur.com/o7VIAan.png)

### Creating a Region
* **Command**: /boss region add <name>
* **TIP**: Select the region first by the Region Tool (you can get it in the /boss tools) menu.

### Removing a Region
* **Command**: /boss region remove <name>
* **Description**: Remove an existing region permanently.

### Visualize a Region
* **Command**: /boss region view <name>
* **Description**: Render the cuboid arena as particles in the world, so you can find the region boundaries easily. This will disappear after a while automatically.

### Teleport to a Region
* **Command**: /boss region tp <name>
* **Description**: Teleport to the center of a Region. There is no warranty that the center of the region does not contain solid blocks, we recommend you use Creative mode so you don't get suffocated in that case.

### List Regions
* **Command**: /boss region list
* **Description**: Browse available regions in an interactive menu. Use your mouse in the chat to issue commands directly.