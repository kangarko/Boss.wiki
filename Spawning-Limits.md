Since Boss can spawn your Bosses automatically, we also included an extensive limit functionality so your server won't get overfeed by Bosses everywhere.

## Global and Individual Limits
Those limits are found in settings.yml file (see below). Here you can set how many Bosses can be in each world or each chunk at maximum

While global limits apply for all Bosses together, individual limits only count the same Bosses.

It is also possible limits for the /boss spawn command (useful if that command is run automatically or via a Command Block), and for Bosses spawned by players using Spawner Eggs.

![a](https://i.imgur.com/9luynTk.png)

### But wait... sometimes there are more Bosses then my limits?
We can only count and control Bosses in loaded chunks (this is where players are). If the player walks around and load more chunks with Bosses saved from earlier, the limits may get slightly exceeded. 

We cannot scan offline chunks because this operation will lag your server (it must be done on the main thread), and big maps would cause lag so big that it would crash the server entirely. 

## Region Limits
If you enable region-based spawning (this means that your Boss will only spawn inside of a region or regions created by /boss region command, WorldGuard, Residence, and other regions...), you can also limit your Bosses per region individually. Simply open a Boss' menu, click Spawning, click Regions, then Boss Regions and 2x right click on the region you want to configure limits to. The first click will enable the spawning in that region, and second will open its settings.

![a](https://i.imgur.com/e1GcdLZ.png)

> The region limits only work for regions made by /boss region command.