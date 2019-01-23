This page covers common issues and gives you tips on maintaining stability over Boss and other Bukkit plugins in general.

# Issues (for questions, see below)

## Boss is lagging my server!
Boss has been optimized and it is tested regularly for performance. Most of the "lag" that is shown on Timings is from Timed Spawning. If you have this option enabled, and you _actually_ feel the lag (remember timings sometimes pop up numbers that don't reflect in-game), consider the following:
* Best way is to lower your Timed_Spawning.Performance.Chunk_Radius to 1. This is enough and you will still see Bosses spawning around you.
* Another big difference is by increasing Timed_Spawning.Delay to at least "1 minute". If you want more Bosses, rather increase their spawn chances in their menu.
* Disable Limits.Individual.Enabled (this turns off individual limits) and Timed_Spawning.Performance.Spawn_Underground (this makes your Bosses only spawn in the top block at the random location we generate, i.e. on the roofs. Performance gain is low but multiplies on big servers, 80+ players).
* Enable Timed_Spawning.Performance.Async_Conditions. This causes no difference in the game except for that much of the work will be done off of the main thread.

**NOTICE IF YOU HAVE TOP / TOPLITE / MASSIVECORE**
While Boss is greatly optimized plugin, we must spawn Bosses on the main server thread for safety. There is no other way and since we apply lots of properties to Bosses such as attributes, those plugins may display Boss in their statistics. _This can safely be ignored._

## My Bosses are not spawning naturally!
Make sure you have enabled the following:
* Timed_Spawning.Enabled is on true in settings.yml. Also check all keys in that section, whether they do not prevent the spawning to happen.
* Timed_Spawning.Delay is reasonable. You must wait in an arena for that given time to see at least *one* Boss to appear.
* Limits.Global and Limits.Individual not exceeding the amount of already spawned bosses per chunk/world.
* Converting.Ignore_From does not contain the spawn reason you are testing against (example: it ignores mobs spawned from spawner by default, so if you are testing it from there it won't work).
* Open your Boss' menu via /boss menu -> Bosses -> Your Boss -> Spawning. There, check Worlds menu whether the chances are not too low and whether your world is included.
* Also note that the spawning conditions such as lightning or region will apply for reinforcements, meaning if you spawn a boss from egg and you kill him, but the Boss should naturally only spawn in a certain region, no reinforcements will appear.

If this does not help, set Debug to [spawning] and check your console for debug messages telling you why the spawning did/did not happen.

## My Bosses are not spawning in regions!
* Check all points in the question above.
* As spawning in regions is essentially timed spawning based on the location condition, check Timed_Spawning section in settings.yml.
* Check Chunk_Radius (how close a player must be to a region) and Delay (how often at least *one* Boss spawns).
* Open your Boss' menu via /boss menu -> Bosses -> Your Boss -> Spawning. There, check Regions menu whether is is correctly set-up. The chances in Worlds also apply for regional spawning.

# Questions

## Can you make animals aggressive / add better AI?
Manipulation with pathfinders (navigation and behavior of entities) is extremely difficult because Bukkit does not have any methods for that, and we need to access deep inside of the Minecraft server. This is very unstable and breaks on each Minecraft release. We are not taking responsibility for broken worlds, players getting kicked and unable to re-join or server crashes and therefore decided to direct our time and effort on other features.

There is an option to make passive-aggressive mobs such as Spider automatically attack nearby players when spawned, also during the day.

## How can I send custom messages or commands when a Boss dies/spawns?
You can run custom commands when the Boss dies or spawns by editing his yml file manually. You can use {killer} variable for the killer (if none, it will be ""), and {boss} for the boss name. Use "tell <message>" to send a message to the killer, and "say <message>" to broadcast message to everyone.
![a](https://i.imgur.com/i1YUu5B.png)

The same applies Spawning.Commands section in that file. 

## Can I spawn Bosses individually at a certain time?
Totally! You can take advantage of the `/boss spawn` command that will spawn a Boss (or a random one) at a certain location, and you can use a third party plugin to schedule this command. We recommend [Mc-Cron](https://www.spigotmc.org/resources/mc-cron-schedule-anything-event-jobs.37632/) as the best plugin for this job.

## Is it possible to let Bosses spawn if you enter a region?
Not directly, but Boss has a command to spawn a Boss manually, so you can use another plugin like [CommandRegions](https://www.spigotmc.org/resources/18001/) with WorldGuard, or even a Command Block to run `/boss spawn` command when a player is nearby or enters the region.

## Can I only allow using Boss Eggs within a region?
If you use [LuckPerms](https://www.spigotmc.org/resources/28140), you can install [ExtraContent](https://github.com/lucko/ExtraContexts) addon and look for "WorldGuard Regions") and simply give `boss.use.spawneregg` permission in that region(s) only.

***

# Common Tips
* To use **[color codes](http://minecraft.gamepedia.com/Formatting_codes) using the & character**, put the entire message in quotes (double quotes "" also work). Example: `Random_Message: '&cHello &aworld'`
* Use `\n` to make a new line. Put the message in quotes. Some systems require different file encoding, see [this](https://github.com/kangarko/Boss/wiki/Use-Right-Encoding) page.

# Maintaining Stability
* To ensure everything is working fine, you should be checking your console logs for errors at least three times a week, depending on your server's size.

# Discovering Errors
* If there is a problem with Boss, we log the error to the errors.log file. Check your Boss/ folder regularly for appearance of this file, and report to us if you have any issues.