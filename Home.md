OtherBlocks is a plugin for the Minecraft Bukkit API that lets you change what blocks and mobs drop when they die or are broken. It is very flexible, but out of the box does nothing. Please read the rest of this page to understand how to configure OtherBlocks to do what you want.

For the latest binary download, see the ongoing discussion thread on the Bukkit forums: <http://forums.bukkit.org/threads/4072/>

Please see the [[Configuration Tips|Configuration-Tips]] page for ideas and ways to achieve specific functionality with OtherBlocks

For valid block, item, creature and tool values, see [[Material and Creature Values|Material-and-Creature-Values]]

For valid data values ("color"), see [[Color and Data Values|Color-and-Data-Values]]

Installing and Configuring
----------

Simply copy the jar file to **plugins/otherblocks.jar**. Out of the box, OtherBlocks does nothing. To make it do what you want, you must edit the file **plugins/otherblocks/config.yml**. An example file is supplied. The syntax of the file is as follows:

```yaml
otherblocks:

     NAME_OF_ORIGINAL_BLOCK:
     - tool: xxx
       drop: xxx
       world: xxx
       color: xxx
       quantity: xxx
       damage: xxx
       chance: xxx

     - tool: xxx
       drop: xxx
     
     - tool: xxx (...and so on...)

    NAME_OF_ORIGINAL_BLOCK@DATA_VALUE:
    - tool: (...and so on...)
```

Here are the definitions of what each part of this template does:

- **NAME_OF_ORIGINAL_ITEM:** this is the block or entity for which you want to change the materials dropped. This can be any block or any creature from the [[Material and Creature Values|Material-and-Creature-Values]] list.

- **NAME_OF_ORIGINAL_BLOCK@DATA_VALUE:** this is how you specify an optional "data value" to match for the block type. There are three different ways you can specify the data value:
  - You can use a named data type as listed in the [[Color and Data Values|Color-and-Data-Values]] page, e.g. _WOOL@RED_ or _LEAVES@BIRCH_
  - You can use a number that corresponds to the internal data values that Minecraft recognizes as listed on <http://www.minecraftwiki.net/wiki/Data_values>, e.g. _WOOL@9_ for cyan wool
  - You can specify a range of numerical values with the syntax **@RANGE-x-y**, e.g. for all crops except fully grown, use _CROPS@RANGE-0-6_

- **tool:** is the weapon that must be used. It can be pretty much any value from the [[Material and Creature Values|Material-and-Creature-Values]] page. It is **_REQUIRED_** unless the original block is a _SPECIAL_ event. There are a few special cases worth mentioning though:
  - If any tool is acceptable, use the value **ANY**
  - If you want the player to use an empty hand, set the value to **AIR**
  - If you want to specify multiple different tools, use the list syntax, e.g. _[ANY_SWORD, DIAMOND_SPADE]_
  - If the original block is a creature, you can set what it drops if killed by another creature (e.g. _CREATURE_SKELETON_) or by another means (e.g. _DAMAGE_FIRE_)
  - You 

- **drop:** is what block you want to be dropped. It can be any block, item or creature.

- **world:** specifies which worlds this applies to. This is **_OPTIONAL_**, and by default drops occur in all worlds.
  - You can also use the list syntax to specify multiple worlds, e.g. _[worlda, worldb]_

- **color:** lets you set the data value of the dropped item. See the [[Color and Data Values|Color-and-Data-Values]] page.

- **quantity:** lets you set how many items you want to be dropped. This is **_OPTIONAL_** and defaults to 1.
  - You can also set a range of values for a randomized quantity, e.g. _quantity: 3-5__

- **damage:** lets you set how much damage the event does to the tool you are holding. This is **_OPTIONAL_** and defaults to 1.
  - This value only applies to tools and armour, things such as dyes will not change colour.

- **chance:** lets you set a probability for the drop to occur as a percentage. This is **_OPTIONAL_** and defaults to 100. You can also set values less than 1%, e.g 0.001 for a tenth of a percent.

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
