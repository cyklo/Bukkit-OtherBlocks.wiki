OtherBlocks is a plugin for the Minecraft Bukkit API that lets you change what blocks and mobs drop when they die or are broken. It is very flexible, but out of the box does nothing. Please read the rest of this page to understand how to configure OtherBlocks to do what you want.

For the latest binary download, see the ongoing discussion thread on the Bukkit forums: <http://forums.bukkit.org/threads/4072/>

Please see the [[Configuration Tips|Configuration-Tips]] page for ideas and ways to achieve specific functionality with OtherBlocks

For valid block, item, creature and tool values, see [[Material and Creature Values|Material-and-Creature-Values]]

For valid data values ("color"), see [[Color and Data Values|Color-and-Data-Values]]

Installing
----------

Simply copy the jar file to **plugins/otherblocks.jar**. Out of the box, OtherBlocks does nothing. To make it do what you want, you must edit the file **plugins/otherblocks/config.yml**. An example file is supplied. The syntax of the file is as follows.

For block, item, color and mob names see the following:

- Blocks and items: [Material.java](https://github.com/Bukkit/Bukkit/blob/master/src/main/java/org/bukkit/Material.java)
- Colors: [DyeColor.java](https://github.com/Bukkit/Bukkit/blob/master/src/main/java/org/bukkit/DyeColor.java)
- Mob names: **"CREATURE_"**, followed by a value from [CreatureType.java](https://github.com/Bukkit/Bukkit/blob/master/src/main/java/org/bukkit/entity/CreatureType.java)

There also exist some special values which are independent of the player. For these, do not define a tool - instead start the drop definitions with a **_- drop:_** line.

- **SPECIAL_LEAFDECAY** - defines what happens when a leaf block decays.

```yaml
otherblocks:

     NAME_OF_ORIGINAL_BLOCK_OR_MOB:

         - tool: NAME_OF_TOOL (or ALL for all tools. You can also use a list, like [toola, toolb] )
           drop: NAME_OF_NEW_DROP
           world: NAME_OF_WORLD (optional, you can also use a list like [worlda, worldb] )
           color: COLOUR_OF_NEW_BLOCK (default WHITE, only applies to WOOL/DYE/INK_SACK drops)
           quantity: AMOUNT_OF_NEW_DROP (optional, default 1)
           damage: TOOL_DAMAGE (optional, default 1)
           chance: DROP_PROBABILITY_PERCENTAGE (optional, default 100, decimals OK)

        - tool: (another tool if you want one)

    ANOTHER_BLOCK:

        - tool: (etc, etc)
```

A Better Example
----------

Here is another example we shall go through bit-by-bit:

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
          quantity: 2-4
    LEAVES@BIRCH:
        - tool: ALL
          drop: APPLE
          chance: 5
    CREATURE_CREEPER:
        - tool: DIAMOND_SWORD
          drop: DIAMOND
          world: creeperworld
    SPECIAL_LEAFDECAY:
        - drop: APPLE
          chance: 10
```

- You can probably ignore the first two lines, as they are general options that govern the whole plugin:
  - **priority** lets you try to fix compatibility issues with other plugins: acceptable values are `lowest`, `low`, `normal`, `high` and `highest`.
  - **verbosity** governs how much information is printed to the console. By default, `normal` prints every single substitution that OtherBlocks will make. If you have many substitutions, set this to `low` to hide them. It will still print error messages.

- "**otherblocks:**" starts the main block of substitutions. Note that from this point on, every line is indented by **at least four spaces, _not tabs_**


  - The first is for when you break a _sand_ block:
    - If you break it with a _gold spade_, you always get _glass_
    - If you break it with a _diamond shovel_, you get _glowstone_ 50% of the time, otherwise sand.
    - The rest of the time, it always drops sand.

  - The second shows the list syntax and how to have a randomized drop quantity. If you break _coal ore_ with either a _diamond_ or _gold pickaxe_, you get between two and four _netherrack_ blocks.

  - The third shows the "all" keyword, and how to select the original block data type. Birch tree leaves drop apples 5% of the time, regardless of tool. Leaves from other trees do not change their behaviour.

  - The fourth shows a mob drop and the multiworld option. If you kill a creeper, with a diamond sword, in the world called "_creeperworld_", it drops a diamond.

  - The final shows the special "leaf decay" event. Leaves decaying drop an apple 10% of the time - less than if you break by hand, in this example.