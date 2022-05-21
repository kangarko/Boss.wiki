This page covers frequently asked questions and provides many tips on making Boss even better. Use CTRL+F to find relevant issues.

## Can you make animals aggressive / add better AI?
**Yes, you can (since Boss 4)!** Just install Citizens and you will be able to enable custom pathfinder in /boss menu > Bosses > Your Boss > Settings > Citizens. Keep in mind this only will affect newly spawned Bosses.

## How to change skins for NPC Bosses?
Open your Boss settings > Citizens Settings and change your skin there. You can have a custom skin and a completely different Boss name!

## How can I customize Player or other Citizen bosses (speed control, follow distance, armor toughness?)
If you have Citizens plugins, enable Citizens integration in your Boss > Settings > Citizens, and you can then customize anything you want and any controller by /npc select while looking at your Boss and then using /npc commands from Citizens plugin for that. 

## How can I send custom messages or commands when a Boss dies/spawns/reached certain health threshold?
**Yes, you can!** Open your Boss menu > Settings > Commands.

## Can I spawn Bosses individually at a certain time?
**Yes, you can!** Simply create a spawn rule for the given time in /boss menu > Spawn Rules.

## Is it possible to let Bosses spawn if you enter a region?
**Yes, you can (since Boss 4)!** Simply create the region using /boss tools and then make a spawn rule using /boss menu > Spawn Rules > Entering a Region.

PS: You can also use the [CommandRegions](https://www.spigotmc.org/resources/18001/) plugin with WorldGuard, or even a Command Block to run `/boss spawn` command when a player is nearby or enters the region.

## Can I only allow using Boss Eggs within a region?
**Yes, using WorldGuard with LuckPerms.**

If you use [LuckPerms](https://www.spigotmc.org/resources/28140), you can install [ExtraContent](https://github.com/lucko/ExtraContexts) addon and look for "WorldGuard Regions") and simply give `boss.use.spawneregg` permission in that region(s) only.

## How to prevent using Boss Eggs in a certain world?
Give your players negative `boss.use.spawneregg` permission for that world. For LuckPerms, the permission needs to be set as "false". For PermissionsEx, it needs to start with an - so it's `-boss.use.spawneregg`.

## How to disable message for X?
Set it to "none", or "", or "[]".

## How to increase maximum Boss health from 2048?
You can increase this in spigot.yml file in your root server folder. BEWARE: Minecraft was never intended to have extremely high health values and thus they will cause issues and weird behavior. If you set the health over 256.0 and have issues, you will get no support. 