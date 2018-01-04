This page covers common issues and gives you tips on maintaining stability over Boss and other Bukkit plugins in general.

## My Bosses are not spawning naturally!
Make sure you have enabled the following:
* Timed_Spawning.Enabled is on true in settings.yml. Also check all keys in that section, whether they do not prevent the spawning to happen.
* Timed_Spawning.Delay is reasonable. You must wait in an arena for that given time to see at least *one* Boss to appear.
* Limits.Global and Limits.Individual not exceeding the amount of already spawned bosses per chunk/world.
* If this does not help, set Debug to [spawning] and check your console for debug messages telling you why the spawning did/did not happen.
* Open your Boss' menu via /boss menu -> Bosses -> Your Boss -> Spawning. There, check Worlds menu whether the chances are not too low and whether your world is included.

## My Bosses are not spawning in regions!
* Check all points in the question above.
* As spawning in regions is essentially timed spawning based on the location condition, check Timed_Spawning section in settings.yml.
* Check Chunk_Radius (how close a player must be to a region) and Delay (how often at least *one* Boss spawns).
* Open your Boss' menu via /boss menu -> Bosses -> Your Boss -> Spawning. There, check Regions menu whether is is correctly set-up. The chances in Worlds also apply for regional spawning.

***

# Common Tips
* To use **[color codes](http://minecraft.gamepedia.com/Formatting_codes) using the & character**, put the entire message in quotes (double quotes "" also work). Example: `Random_Message: '&cHello &aworld'`
* Use `\n` to make a new line. Put the message in quotes. Some systems require different file encoding, see [this](https://github.com/kangarko/Boss/wiki/Use-Right-Encoding) page.

# Maintaining Stability
* To ensure everything is working fine, you should be checking your console logs for errors at least three times a week, depending on your server's size.

# Discovering Errors
* If there is a problem with Boss, we log the error to the errors.log file. Check your Boss/ folder regularly for appearance of this file, and report to us if you have any issues.