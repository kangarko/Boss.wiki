Boss uses an extensive drop system. Everything is customizable via an in-game GUI.

## Item drops
In a nutshell, every drop you want your Boss to have can simply be achieved by dragging your desired item into your Boss drop menu found in his Death settings.

You can also toggle **Vanilla drops**, which means you can disable/enable the drops the Boss would naturally drop, such as bones for skeletons or rotten flesh for zombies.

![a](https://i.imgur.com/lheRD73.png)

## Drop chances
Each item in the drop menu can have an individual chance ranging from 1% to 100% to be dropped. You can customize this by simply right/left clicking your mouse in the "Edit Chances" mode of the menu.

You can also edit the **Edit Quantity** meaning you don't have to click 100 times to achieve 0% drop like a crazy psychopath, instead, you can set the quantity to 20 to only click 5 times.

We also offer **Single drops** mode. In that mode, we evaluate all drops against their chances and stop the drop after the first successful drop, so that only 1 item will be dropped. When this is disabled, we evaluate all items in the menu against their individual drop chances and drop each one that matches.

![b](https://i.imgur.com/yABPpUB.png)

## Inventory drops and PvP spreads
If it's vital that everyone who participated in the kill of your Boss is rewarded, we offer the Inventory Drops option. Instead of dropping the loot on the floor, we give the rewards to every single last player who attacked the Boss.

![c](https://i.imgur.com/dImcbOy.png)

There are currently two options for that mode - player and time limit. You can specify the amount of last players who will be rewarded, as well as the time in seconds in which they had must cause damage for the boss to be counted.

![d](https://i.imgur.com/WAeM2EL.png)
![e](https://i.imgur.com/ajzYANz.png)

## Developer API
If you are a power user, we offer an extensive API so that you can take over the drop system completely.

Simply start by listening to BossDeathEvent and use the getDrops() function or the Boss model to get the Boss drops, where you can clear them completely or edit them to your likings.

More about the API on its separate page.