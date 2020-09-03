This page covers frequently asked questions and provides many tips on making Boss even better. Use CTRL+F to find relevant issues.

## Can you make animals aggressive / add better AI?
Manipulation with pathfinders (navigation and behavior of entities) is extremely difficult because Bukkit does not have any methods for that, and we need to access classes in the NMS package that is undocumented, obfuscated and unsupported by Bukkit/Spigot. Additionally, it is owned by Mojang and there is no guarantee on how it is going to look like on the next update.

We are not willing to take any responsibility for broken worlds, corrupted data, players getting kicked and unable to re-join or server crashes and therefore decided to direct our time and effort on other features.

PS: There is an option to make passive-aggressive mobs such as Spider automatically attack nearby players when spawned, also during the day.

PPS: If you need custom guardians or player bosses, check out the Citizens plugin.

## How can I send custom messages or commands when a Boss dies/spawns?
You can run custom commands when the Boss dies or spawns by editing his yml file manually. You can use {location} variable for Boss' location, {killer} variable for the killer (if none, it will be ""), and {boss} for the boss name. Use "tell <message>" to send a message to the killer, and "say <message>" to broadcast message to everyone.
![a](https://i.imgur.com/i1YUu5B.png)

The same applies Spawning.Commands section in that file. 

## Can I spawn Bosses individually at a certain time?
Totally! You can take advantage of the `/boss spawn` command that will spawn a Boss (or a random one) at a certain location, and you can use a third party plugin to schedule this command. We recommend [Mc-Cron](https://www.spigotmc.org/resources/mc-cron-schedule-anything-event-jobs.37632/) as the best plugin for this job.

## Is it possible to let Bosses spawn if you enter a region?
Not directly, but Boss has a command to spawn a Boss manually, so you can use another plugin like [CommandRegions](https://www.spigotmc.org/resources/18001/) with WorldGuard, or even a Command Block to run `/boss spawn` command when a player is nearby or enters the region.

## Can I only allow using Boss Eggs within a region?
There are two easy ways to achieve this:

**Using our own region system**
1. Set `Egg_Spawning.Spawn_If_Event_Cancelled` to `false` in settings.yml. That will disable Boss Eggs when other plugin cancelled it, such as Residence or WorldGuard.
2. Set `Egg_Spawning.Check_Regions` to `true` in setting.yml. Only allow spawning if the Boss is inside his allowed spawning regions.
3. Configure the regions in which your Boss may spawn in his menu -> Spawning -> Regions. You can use the region list both as whitelist or blacklist.

**Using WorldGuard with LuckPerms**
If you use [LuckPerms](https://www.spigotmc.org/resources/28140), you can install [ExtraContent](https://github.com/lucko/ExtraContexts) addon and look for "WorldGuard Regions") and simply give `boss.use.spawneregg` permission in that region(s) only.

## How to prevent Boss spawn in a certain world?
Give your players negative `boss.use.spawneregg` permission for that world. For LuckPerms, the permission needs to be set as "false". For PermissionsEx, it needs to start with an - so it's `-boss.use.spawneregg`.

## How to disable skill messages?
Set the Message to [] or "".

![a](https://i.imgur.com/rnEiVcR.png)

## How to increase maximum Boss health from 2048?
You can increase this in spigot.yml file in your root server folder. BEWARE: Minecraft was never intended to have extremely high health values and thus they will cause issues and weird behavior. If you set the health over 256.0 and have issues, you will get no support. 