![img](https://i.imgur.com/rkAXikf.png)

Imagine you are digging inside a dark cave, when a suddenly a Boss appears in front of you! Boss support Natural Spawning, so the Bosses you create may (and will!) appear in your worlds, at your will.

## Natural Spawning
When a monster of the same type is spawned naturally (e.g. Zombie, Skeleton, Wither, ...), there is a chance that it will be transformed into boss (that you configure - see below). This is called Boss Transformation.

But there is a problem... what if your server does not have spawning enabled? What if you wish MORE Bosses?

then ...

## Timed Spawning
Each time (you specify!) we scan your entire world and in each chunk (area 16*16 blocks) there is a (configurable) chances that an extra Boss will appear.

#### NB! You must set Per-World spawning for this function, as well as all conditions below must be met for your Boss to appear.

## Per-World Spawning
Each world can have custom settings for how likely it is for a Boss to be transformed. Simply use your mouse to specify the transformation chance, per each world independently.

![img](https://i.imgur.com/HvtRfRq.png)

## Per-Biome Spawning
Since Boss 1.3.0, you can configure the exact biomes and a chance for a Boss to spawn in each one.

## Per-Region Spawning
Since Boss 1.5.0, you can configure how many Bosses should appear in each region (see Regions from Other Plugins below) individually.

## Conditions
We support spawning conditions such as time, lightning level, height (y-coordinate), thunder or rain. For the first three, you can set a range (for example only spawn Bosses between 32-64 y-level of your world).

![img](https://i.imgur.com/SXL6WGC.png)

## Can I spawn Bosses individually at a certain time?
Totally! You can take advantage of the /boss spawn command that will spawn a Boss (or a random one) at a certain location, and you can use a third party plugin to schedule this command. We recommend [Mc-Cron](https://www.spigotmc.org/resources/mc-cron-schedule-anything-event-jobs.37632/) as the best plugin for this job.

## Regions
On top of that, each Boss can be configured to only appear in certain regions. 

### How to Create a Boss Region?
1. Obtain a Region Tool via /boss tools
2. Right click a block to set the primary point, and left click a block to set the secondary region point.
3. Run /boss region add <name>

The selection is visualized so you always know how big the region is.
![img](https://i.imgur.com/o2uYAwY.png)

### Regions from Other Plugins
In addition, the following third party plugins are supported seamlessly: Factions (Factions MCore, FactionsUUID, Factions 1.6, Factions One and LegacyFactions), Residence, Towny and WorldGuard.

![img](https://i.imgur.com/FLtsOeW.png)