# Messages and placeholders

One of the most wanted features with the original plugin was the ability to change/translate the messages. So I did that!
Below you'll find an explanation of when every message is sent and available placeholders for them.

If you're looking for what colors you can use, take a look here: [click me](https://www.spigotmc.org/attachments/example2-png.188806/)


***

## Let's get to it!


* `hookedByMessage:` - This message is sent to the player who has been hooked. You can use `%player%` to display just the name of the player who hooked and `%player_display_name%` to display the full name as you see it in chat (with ranks and colors).

* `hookedPlayerMessage:` - This message is sent to the player who hooked another player. You can use both `%player%` and `%player_display_name%`.

* `hookedEntityMessage:` - This message is sent to the player who hooked some entity (mob/animal). You can use `%entity%` to display the entity type (custom names will not be displayed) and `%entity_name%` which will display the name of the entity (will default to the entity type if the entity doesn't have a custom name).

* `hookedItemMessage:` - This message is sent to the player when he hooked an item/items. The `%amount%` placeholder just shows how many items are in the hooked stack. And `%item%` shows what the hooked item is.

* `cooldownMessage:` - This message is sent to the player when the `timeBetweenGrapples` is higher than 0 and the player still has a cooldown between the grapples.

* `noHookMessage:` - This message is sent to the player when he tries to pull some player that cannot be pulled (has `grapplinghook.player.nopull` permission). Can be configured with `%player%` and `%player_display_name%`.

* `disabledWorld:` - This message is sent to the player when he tries to use the grappling hook in a world that isn't on the `allowedWorlds` list.

* `notEnoughPermission:` - This message is sent to the player when he tries to execute a command he doesn't have permissions to execute.

* `playerGiveGrappling:` - This message is sent to the player when some other player gives him a grappling hook with a command. Can be configured with `%player%` and `%player_display_name%`. The `%uses%` placeholder simply displays how many uses the grappling hook has.

* `serverGiveGrappling:` - This message is sent to the player when the console executed the command to give the player a grappling hook. Only available placeholder for this one is `%uses%`.

* `incorrectArgumants:` - This message is sent to the player when he did the command wrong. It's followed by displaying the correct usage of the command (this cant be changed in the config).

* `playerNotFound:` - This message is sent to the player when he tried to give a grappling hook via command to some player who is not online.

* `configReloaded:` - This message is sent when the config was reloaded with `/gh reload`.
