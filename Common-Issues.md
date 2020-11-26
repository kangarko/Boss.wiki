This page covers common issues and gives you tips on maintaining stability over Boss and other Bukkit plugins in general.

## DO NOT USE SPACES IN YOUR WORLDS, THIS IS UNSUPPORTED!

## Boss is lagging my server!
Boss has been optimized and it is tested regularly for performance. Most of the "lag" that is shown on Timings is from Timed Spawning. If you have this option enabled, and you _actually_ feel the lag (remember timings sometimes pop up numbers that don't reflect in-game), consider the following:

* Best way is to lower your **Timed_Spawning.Performance.Chunk_Radius** to 1. This is enough and you will still see Bosses spawning around you.
* Another big difference is by increasing Timed_Spawning.Delay to at least "1 minute". If you want more Bosses, rather increase their spawn chances in their menu.
* Disable Limits.Individual.Enabled (this turns off individual limits) and Timed_Spawning.Performance.Spawn_Underground (this makes your Bosses only spawn in the top block at the random location we generate, i.e. on the roofs.
* **For maximum performance boost, disable Limits.Individual and Limits.Global**. MC 1.14 has some performance issues for checking all living entities when those limits are used, but if you are spawning Bosses only in regions you don't really need this option. Disabling both options will give you maximum performance boost.

**NOTICE IF YOU HAVE TOP / TOPLITE / MASSIVECORE**
While Boss is greatly optimized plugin, we must spawn Bosses on the main server thread for safety. There is no other way and since we apply lots of properties to Bosses such as attributes, those plugins may display Boss in their statistics. _This can safely be ignored._

## I'm getting "Timed Spawn took XX ms!" messages
This is to notify you that a Boss spawn took longer than usual. In some cases this is simply caused by your server saving data or another plugin saving data or performing an operation etc., and since we spawn Bosses on the main thread, we need to wait. If it happens only here and there, that's normal. However if it starts happening unbearably and you see our plugin popping up on your timings and causing and in-game lag, here's some tips on what you can do about it:

* Check how many regions you have in your Spawning. The higher the number the more regions we have to check, iterating through each one and comparing location. This mathematical operation accumulates and can cause a slowdown when performed too many times.
* **Set your Debug key in settings.yml to 'ts-map' and restart**. Notice the messages in your console when a Boss is spawned. If you can't fix the cause, contact us and we'll assist you. You can also set the Debug to all '[spawning, spawning-lag, ts-map]' to print every spawning information possible (a lot) to discover the cause easier.

## Bosses are not spawning naturally!
Make sure you have enabled the following:
* Timed_Spawning.Enabled is on true in settings.yml. Also check all keys in that section, whether they do not prevent the spawning to happen.
* Timed_Spawning.Delay is reasonable. You must wait in an arena for that given time to see at least *one* Boss to appear.
* Limits.Global and Limits.Individual not exceeding the amount of already spawned bosses per chunk/world.
* Converting.Ignore_From does not contain the spawn reason you are testing against (example: it ignores mobs spawned from spawner by default, so if you are testing it from there it won't work).
* Open your Boss' menu via /boss menu -> Bosses -> Your Boss -> Spawning. There, check Worlds menu whether the chances are not too low and whether your world is included.
* Also note that the spawning conditions such as lightning or region will apply for reinforcements, meaning if you spawn a boss from egg and you kill him, but the Boss should naturally only spawn in a certain region, no reinforcements will appear.

If this does not help, set your Debug key in settings.yml to [spawning] and check your console for debug messages telling you why the spawning did/did not happen. If you need help open an Issue here and post the console output there.

## Bosses are not spawning in regions!
* Check all points in the question above.
* As spawning in regions is essentially timed spawning based on the location condition, check Timed_Spawning section in settings.yml.
* Check Chunk_Radius (how close a player must be to a region) and Delay (how often at least *one* Boss spawns).
* Open your Boss' menu via /boss menu -> Bosses -> Your Boss -> Spawning. There, check Regions menu whether is is correctly set-up. The chances in Worlds also apply for regional spawning.

If this does not help, set your Debug key in settings.yml to [spawning] and check your console for debug messages telling you why the spawning did/did not happen. If you have an open ticket, paste these messages to your ticket.

## Bosses are not spawning from spawners!
* The mob spawner has the same conditions for spawning as the vanilla Minecraft. If spawning a hostile mob such as Zombie, it must therefore be a night for the mob to appear.

## Boss name doesn't displayed
Likely caused by a mob stacking plugin. Unfortunately this makes Boss names incompatible.

## The menu doesn't work properly / Items disappear in the menu!
Oftentimes when you experience disappearing items or broken GUI menus, it is caused by another plugin. 

Plugins such as CMI or OpenInv may cause this, always make sure to test without them before reporting issue on our end.

***

# Common Tips
* To use **[color codes](http://minecraft.gamepedia.com/Formatting_codes) using the & character**, put the entire message in quotes (double quotes "" also work). Example: `Random_Message: '&cHello &aworld'`
* Use `\n` to make a new line. Put the message in quotes. Some systems require different file encoding, see [this](https://github.com/kangarko/Boss/wiki/Use-Right-Encoding) page.

# Maintaining Stability
* To ensure everything is working fine, you should be checking your console logs for errors at least three times a week, depending on your server's size.

# Discovering Errors
* If there is a problem with Boss, we log the error to the errors.log file. Check your Boss/ folder regularly for appearance of this file, and report to us if you have any issues.