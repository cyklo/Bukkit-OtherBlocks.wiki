OtherBlocks is a plugin for the Minecraft Bukkit API that lets you change what blocks and mobs drop when they die or are broken. It is very flexible, but out of the box does nothing. Please read the rest of this page to understand how to configure OtherBlocks to do what you want.

For the latest binary download, see the ongoing discussion thread on the Bukkit forums: <http://forums.bukkit.org/threads/4072/>

Please see the [[Configuration Tips]] page for ideas and ways to achieve specific functionality with OtherBlocks

Installing
----------

To install, simply move the jar file to **plugins/otherblocks.jar**

Out of the box, OtherBlocks does nothing. To make it do what you want, you must edit
the file **plugins/otherblocks/config.yml**. A sample configuration is provided for you (_config.sample.yml_),
but here is another:

```yaml
priority: lowest
verbosity: normal

otherblocks:
    SAND:
        - tool: GOLD_SPADE
          drop: GLASS
        - tool: DIAMOND_SPADE
          drop: GLOWSTONE
          chance: 50
    COAL_ORE:
        - tool: [GOLD_PICKAXE, DIAMOND_PICKAXE]
          drop: NETHERRACK
          quantity: 2
    LEAVES:
        - tool: ALL
          drop: APPLE
          chance: 5
    CREATURE_CREEPER:
        - tool: DIAMOND_SWORD
          drop: DIAMOND
          world: creeperworld
```

Let's go through this config file piece by piece: