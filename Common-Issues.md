This page covers common issues and gives you tips on maintaining stability over Boss and other Bukkit plugins in general.


# IMPORTANT:

## Using stacking plugins?

Boss™ supports StackMob, RoseStacker and WildStacker, but not others (yet). If you are using a popular free stacking plugin simply open at ticket and we'll add support for it, otherwise it will be incompatible.

## Using Purpur / non-Paper forks? 

Weird forks tend to remove our Boss tag breaking our entities! Test using [Paper](https://papermc.io) if having issues before opening a ticket. We are a small dev team and can't test using 159+ forks on the market, I hope you understand.

## Citizens API limitations
If a Boss is linked with Citizens, the other plugin takes care of most of its attributes and features. Unfortunately in some cases this breaks Boss' settings as we are relying on the native Bukkit API. This is NOT a bug in Boss, but rather in the fact that Citizens re-implements vanilla features to be more customizable. You would need to use the /npc command to reconfigure your Boss manually.

***

## Bosses disabling after restart or losing abilities / Boss Eggs / Riding broken!
* **DO NOT USE SPACES IN YOUR WORLDS**, THIS IS UNSUPPORTED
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

## How to give Bosses HEX / RGB colored names?
Open the Boss menu in "/boss menu" > select Boss > Settings > Alias and edit its alias. 

Use the MiniMessage format such as `"<#123456>My Boss Name"`.

## Console spams with "Named entity X was slain by Y" messages
Set "settings.log-named-deaths" to "false" in spigot.yml file in the root server folder.

## Odd creative inventory issues (ViaVersion/ProtocolSupport) / Menu doesn't work properly / Items disappear in the menu!
Unfortunately this is unrelated to Boss but how these packet hacking plugins handle inventories: https://i.imgur.com/L7iKd90.png This is a wontfix for us unfortunately, you'd have to switch into survival or clear your inventory.

Also, plugins such as CMI or OpenInv may cause this, always make sure to test without them before reporting issue on our end.

## Boss name doesn't display
Likely caused by a mob stacking plugin. We support StackMob as an exception. If you have another plugin, try contacting their developer. We are nice and give them a free copy so they can integrate with us.

## Dragon boss behavior issues
Unfortunately Minecraft vanilla behavior is inconsistent when spawning dragons manually. You can experiment with custom rules to change the spawning phase of the dragon to find another behavior of him.

# Common Tips
* To use **[color codes](http://minecraft.gamepedia.com/Formatting_codes) using the & character**, put the entire message in quotes (double quotes "" also work). Example: `Random_Message: '&cHello &aworld'`
* Use `\n` to make a new line. Put the message in quotes. Some systems require different file encoding, see [this](https://github.com/kangarko/Boss/wiki/Use-Right-Encoding) page.