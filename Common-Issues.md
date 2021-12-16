This page covers common issues and gives you tips on maintaining stability over Boss and other Bukkit plugins in general.

## Common Mistakes:
* **DO NOT USE SPACES IN YOUR WORLDS**, THIS IS UNSUPPORTED
* **NOTICE IF YOU HAVE SPARK / TOP / MASSIVECORE**: While Boss is greatly optimized plugin, we must spawn Bosses on the main server thread for safety. There is no other way and since we apply lots of properties to Bosses such as attributes, those plugins may display Boss in their statistics. _This can safely be ignored._

## Bosses disabling after restart or losing abilities / Boss Eggs / Riding broken!
* **SimplePets or other pets plugins** are known to cause this, you need to exclude your Boss type from them or ask their developer to add an exception for Boss.
* **StackMob, MobStacker and other mob stacking plugins** will break Bosses, again, contact their author to add an exception for Boss. We have an exception for StackMob to not stack Bosses when spawned.
* **ViaVersion, ProtocolSupport and other packet hacks** may break Boss Eggs in creative inventory, riding of Bosses, and weird stuff. Always test without those plugins first before reporting issues with Boss.

## Bosses are not spawning!
* Check Spawning Limits for your Boss (/boss menu > Bosses > Your Boss > Spawning Limits).
* Check if your Spawn Rule has the Boss included, check its delay, chance and other properties.
* Check if other plugins or server are not blocking mob spawning (WorldGuard, GriefPrevention, Factions, Residence, Towny, PlotSquared etc.)
* Try spawning the Boss with its egg, using /boss egg to see if you get an error message with more info.
* Set the Debug key in settings.yml to [spawning], restart (not reload), and see the console for more information.

Use Spawn Eggs to often discover why Bosses are not spawning, we will give you a smart message so you avoid wasting time:
![a](https://i.imgur.com/DelmK5F.png)

## Odd creative inventory issues (ViaVersion/ProtocolSupport)
Unfortunately this is unrelated to Boss but how these packet hacking plugins handle inventories: https://i.imgur.com/L7iKd90.png This is a wontfix for us unfortunately, you'd have to switch into survival or clear your inventory.

## Boss name doesn't displayed
Likely caused by a mob stacking plugin. We support StackMob as an exception. If you have another plugin, try contacting their developer. We are nice and give them a free copy so they can integrate with us.

## The menu doesn't work properly / Items disappear in the menu!
Plugins such as CMI or OpenInv may cause this, always make sure to test without them before reporting issue on our end.

# Common Tips
* To use **[color codes](http://minecraft.gamepedia.com/Formatting_codes) using the & character**, put the entire message in quotes (double quotes "" also work). Example: `Random_Message: '&cHello &aworld'`
* Use `\n` to make a new line. Put the message in quotes. Some systems require different file encoding, see [this](https://github.com/kangarko/Boss/wiki/Use-Right-Encoding) page.

# Maintaining Stability
* To ensure everything is working fine, you should be checking your console logs for errors at least three times a week, depending on your server's size.

# Discovering Errors
* If there is a problem with Boss, we log the error to the errors.log file. Check your Boss/ folder regularly for appearance of this file, and report to us if you have any issues.