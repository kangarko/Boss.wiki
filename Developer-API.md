![img](https://i.imgur.com/8IbSez6.png)
Boss contains easy-to-understand developer API that allows you to find and track Bosses, add or remove Bosses, or edit custom skills

## Importing the API

We host Boss API on guaranteed-availability servers for fair use. Below is an example of importing Boss API into your plugin using Maven. Put the following into your `<dependencies>` section of your pom.xml file.

````xml
<repository>
    <id>mineacademy-repo</id>
    <url>https://bitbucket.org/kangarko/libraries/raw/master</url>
</repository>
````

And put the following dependency into your `dependencies` section of the same file. Please see https://github.com/kangarko/Boss/releases/ for the latest version.

````xml
<dependency>
    <groupId>org.mineacademy.plugin</groupId>
    <artifactId>Boss-API</artifactId>
    <version>3.8.0</version>
    <version>provided</version>
</dependency>
````

## All API Classes 
![img](https://i.imgur.com/FE9owGu.png)

Where should you start? Use BossAPI to access main API calls and BossSkillRegistry to add custom skills.

## Adding New Skills
Creating new skills is a simple process that takes two steps. Firstly, you need to create the skill itself. Then, you need to register it within the plugin. **They will appear in the Boss' menu automatically.**

### Creating a new Skill
Please take a look at the example skill to understand how a Skill should be made. We use open-source library Designer available in our main repository.

```java
package org.mineacademy.boss.model.skills;

import java.util.HashMap;
import java.util.Map;

import org.bukkit.entity.Entity;
import org.bukkit.entity.LivingEntity;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.mineacademy.boss.api.BossSkill;
import org.mineacademy.boss.api.BossSkillDelay;
import org.mineacademy.boss.api.SpawnedBoss;
import org.mineacademy.boss.util.BossUtil;
import org.mineacademy.designer.model.ItemCreator;
import org.mineacademy.remain.model.CompMaterial;

public final class SkillTeleport extends BossSkill {

	/**
	 * How many blocks away from the Boss to look for?
	 */
	private int radius;

	/**
	 * The maximum amount of players to teleport at once.
	 */
	private int players;

	@Override
	public final String getName() {
		return "Teleport Player";
	}

	@Override
	public final BossSkillDelay getDefaultDelay() {
		return new BossSkillDelay("45 seconds", "2 minutes");
	}

	@Override
	public final boolean execute(SpawnedBoss spawned) {
		final LivingEntity en = spawned.getEntity();

		boolean success = false;
		int teleported = 0;

		for (final Entity nearby : en.getNearbyEntities(radius, radius - 1, radius))
			if (nearby instanceof Player) {
				if (!BossUtil.canBossTargetV2((Player) nearby))
					continue;

				if (teleported > players)
					break;

				nearby.teleport( en.getLocation() );

				sendSkillMessage((Player) nearby, spawned);
				success = true;
				teleported++;
			}

		return success;
	}

	@Override
	public String[] getDefaultMessage() {
		return new String[] {
				"You are now facing the {boss} himself!",
				"Welcome! {boss} has &cteleported you &7closer!",
				"Don't run away from me! Fight like a man!"
		};
	}

	@Override
	public ItemStack getIcon() {
		return ItemCreator.of(
				CompMaterial.ENDER_EYE,
				"Teleport Player",
				"",
				"Boss will teleport",
				"distant player to self.")
				.build().make();
	}

	@Override
	public void readSettings(Map<String, Object> map) {
		radius = (int) map.getOrDefault("Radius", 5);
		players = (int) map.getOrDefault("Max_Players_At_Once", 2);
	}

	@Override
	public Map<String, Object> writeSettings() {
		final Map<String, Object> map = new HashMap<>();

		map.put("Radius", radius);
		map.put("Max_Players_At_Once", players);

		return map;
	}

	@Override
	public String[] getDefaultHeader() {
		return new String[] {
				"  Radius - How many blocks around should the Boss search for players",
				"           to teleport them?",
				"  Max_Players_At_Once - The amount of players to teleport at once"
		};
	}
}

```

### Registering a Skill
When your plugin enables, register the skill inside of the Boss plugin:

```java
BossSkillRegistry.register(new SkillTeleport ());
```

## The Main Class
```java
/**
 * The main API class for the Boss plugin.
 */
public final class BossAPI {

	/**
	 * The instance of the Boss manager.
	 */
	private static final BossManager manager = BossPlugin.getBossManager();

	/**
	 * Create a new Boss
	 *
	 * @param fileName the file name in bosses/ folder
	 * @return a Boss, or null if not found
	 */
	public static Boss createBoss(EntityType type, String fileName) {
		return manager.createBoss(type, fileName);
	}

	/**
	 * Remove an existing boss by name
	 *
	 * @param name the Boss' name
	 */
	public static void removeBoss(String name) {
		manager.removeBoss(name);
	}

	/**
	 * Determines whether or not this item holds a valid Boss spawner egg registered
	 * within the Boss plugin.
	 *
	 * @param item the {@link ItemStack}
	 * @return if this item holds a Boss
	 */
	public static boolean isBoss(ItemStack item) {
		return manager.findBoss(item) != null;
	}

	/**
	 * Determines if the entity is registered within the Boss plugin.
	 *
	 * @param entity the {@link Entity}
	 * @return if this entity is a Boss
	 */
	public static boolean isBoss(Entity entity) {
		return manager.findBoss(entity) != null;
	}

	/**
	 * Attempts to find a registered Boss from an entity.
	 *
	 * @param entity the entity to search for
	 * @return a Boss, or null if not found
	 */
	public static Boss getBoss(Entity entity) {
		return manager.findBoss(entity);
	}

	/**
	 * Attempts to find a registered Boss from an item.
	 *
	 * @param item the item to evaluate
	 * @return a Boss, or null if not found
	 */
	public static Boss getBoss(ItemStack item) {
		return manager.findBoss(item);
	}

	/**
	 * Attempts to find a registered Boss directly from its file name.
	 *
	 * @param fileName the file name in bosses/ folder
	 * @return a Boss, or null if not found
	 */
	public static Boss getBoss(String fileName) {
		return manager.findBoss(fileName);
	}

	/**
	 * Get all active Bosses in the specific world.
	 *
	 * @param world the world to look in
	 * @return the active Bosses in the world
	 */
	public static Collection<SpawnedBoss> getBosses(World world) {
		return manager.findBosses(world);
	}

	/**
	 * Get all active Bosses in the specific chunk.
	 *
	 * @param chunk the chunk to look in
	 * @return the active Bosses there
	 */
	public static Collection<SpawnedBoss> getBosses(Chunk chunk) {
		return manager.findBosses(chunk);
	}

	/**
	 * Get all installed Bosses as unmodifiable list
	 *
	 * @return all available bosses
	 */
	public static Collection<Boss> getBosses() {
		return manager.getBosses();
	}

	/**
	 * Get the list of all {@link EntityType} that the the Boss may be of.
	 *
	 * @return a list of all valid Boss' entity types
	 */
	public static List<EntityType> getValidTypes() {
		return Collections.unmodifiableList(BossManager.getValidTypes().getRaw());
	}
}

```