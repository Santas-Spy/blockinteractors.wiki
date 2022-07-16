`debug-level`: This is the level of debug info that should be sent to the console.
  0: Only error logging and essential messages
  1: Information thats useful in debugging the config files and working out what might be happening
  2: Mainly used for debugging code rather than config.yml. This will cause lots of spam and there arent many cases where this should be used

`block-breaker-items`: A list of items that should be used to signal that this dispenser is a block breaker. For vanilla items case doesn't matter but for custom items (if using with SantasCrafting) case will matter.

`block-placer-items`: A list of items that should be used to signal that this dispenser is a block placer. For vanilla items case doesn't matter but for custom items (if using with SantasCrafting) case will matter.

`block-miner-items`: A list of items that should be used to signal that this dispenser is a block miner. For vanilla items case doesn't matter but for custom items (if using with SantasCrafting) case will matter.

`fuel-sources`: A set of items that can be used as fuel in a miner. These do not need to be actual fuel sources, you could technically use Iron Pickaxes as a fuel source if you wanted. The fuel name needs to be the items name and not a placeholder. This means if using a custom item you need `CUSTOM:` infront of its name. `timer:` specifies the delay in ticks between the miner starting and finishing its task. At the end of finishing a task, if the miner is still powered it will try to mine again. Note that if a timer is set below 1 it would cause the server to lag terribly or crash, and so it will be set back to 1 for safety.

`mineable-blocks`: A List of blocks that can be mines by the miners. The name of the block needs to be its actual name and not a placeholder. items listed in `fuels` are the valid fuels for this block (so you can require a higher tier of fuel for a higher tier of block) and they must have first been declared in `fuel-sources`. `gives` is the result of the mining. The result format is `[itemname]:[amount]`. Note that since custom items can be the result it may look like this `CUSTOM:[itemname]:[amount]` but this is fine and the plugin will handle it.

