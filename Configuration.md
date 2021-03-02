# Configuration

***

So you downloaded my plugin and wonder how to configure it. Well, wonder no more! This page will explain every single configuration option to you.

If you're simply looking for the default config check here: [Default Configuration](https://github.com/Lerbiq/Grappling-Hook/blob/master/src/main/resources/plugin.yml).


***

## So shall we?


* `usePermissions: true` - If you set this to _true_ the plugin will use permissions for crafting and pulling players, items, mobs, animals, and the player itself. If set to _false_, everyone will be able to craft any recipe and use the grappling hook if the use isn't limited another way (eg. allowedWorlds and nopull permission).



* `sendMesasges: true` - If set to _true_ the plugin will send a message to the player when they pull a player, item, mob, or animal. It will also send a message to the hooked player. If set to _false_ none of those messages will be sent.



* `Uses:`
  `wood: 5`
  `stone: 10`
  `iron: 20`
  `gold: 25`
  `diamond: 100`
  `netherite: 150` - Changing this number will change how many uses will the crafted grappling hook have. Use integer values only (numbers without decimal values).

  So, if you change `netherite: 150` to `netherite: 300` and then craft a netherite grappling hook, it will have 300 uses. (Eg. you can use it 300 times before it breaks)

  **Note:** Changing netherite uses on versions lower than 1.16 will do nothing. The plugin loads the netherite recipe only on 1.16+ versions.



* `teleportToHook: false` - When you change this to _true_ the plugin will teleport the players, mobs, and animals to the hook. Items are teleported by default. When set to _false_ the plugin will apply "knockback" to the player, mobs, and animals.



* `disableCrafting: false` - Changing this to _true_ will make it impossible for players to craft the grappling hook. You will need to give it to players with commands. Setting this to _false_ will allow players to craft it as usual.



* `fallDamageWithHook: false` - Changing this to _true_ will basically turn off fall damage protection for the players, mobs, and animals. If set to _false_ the players, mobs, and animals won't take fall damage when you pull them, and they fall.



* `timeBetweenGrapples: 0` - How much time in seconds the players must wait between pulling themselves or other entities/players.

* `allowedWorlds:`
  `- "world"`
  `- "world_nether"`
  `- "world_the_end"` - List of worlds the player can use the grappling hook in. Put every world on its own line (like in the default config) and don't forget to use the double-quotes. If you're not sure what the names of the worlds are check the name of the world folders.


