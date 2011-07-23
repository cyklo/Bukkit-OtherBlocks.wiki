OtherBlocks is a plugin for the Minecraft Bukkit API that lets you change what blocks and mobs drop when they die or are broken. It is very flexible, but out of the box does nothing. Please read the rest of this page to understand how to configure OtherBlocks to do what you want.

For the latest download, see the Bukkit forum thread: <http://forums.bukkit.org/threads/21074/>

[[Config Examples and Ideas]] (ideas and ways to achieve specific functionality with OtherBlocks)

[[Material and Creature Values|Material-and-Creature-Values]] (block, item, creature and tool values)

[[Color and Data Values|Color-and-Data-Values]] (a list of valid color or data values)

[[Configuration Parameters]]

Installing and Configuring
----------

Extract the files (jar and OtherBlocks folder) into your plugins folder. 

Out of the box, OtherBlocks does nothing. To make it do what you want, edit the file **plugins/OtherBlocks/otherblocks-globalconfig.yml**. Example files are supplied and can be enabled simply by changing "no" to "yes".  Additional custom configuration can be included at the bottom of the global file or you can add your own files.  Drop parameters are details further down this page.

```
include-files: 
## OtherBlocks example files
    ob-fix_undroppables: no      # fix glass, bookshelf, boat and stairs drops
    ob-goldtools-basic: no       # allow gold-pickaxe chance to get ice & glowstone, gold-hoe chance to get grass
    ob-goldtools-smelt: no       # gold-pickaxe smelts ores to ingots, sand to glass, etc
    ob-leaf_overhaul: no         # overhaul leaf drops (apples, cocoa beans, leaves, sticks & a very small chance of golden apple)
    ob-playerdeath_zombie: no    # players drop zombies on death (that's it - see undead_chaos for more fun :D)
    ob-undead_chaos: no          # the undead shall rise again! Includes players dropping zombies/skeletons
#    ob-random_examples: no      # For crazy testing only :) Read through examples before activating.

## Other users overhauls
    overhaul-catballs: no        # great example/playable config from Catballs (disable "ob" configs before using this one, otherwise you might have too many drops)
    overhaul-zarius: no          # Zar's messy config (I run this with no other includes, at the moment)
```

The syntax of the files (note: most of the parameters are optional) is as follows:

```yaml
otherblocks:

     NAME_OF_ORIGINAL_BLOCK:
     - tool: xxx
       toolexcept: xxx
       drop: xxx
       color: xxx
       quantity: xxx
       chance: xxx
       worlds: xxx
       damagetool: xxx
       damageattacker: xxx
       event: xxx
       weather: xxx
       biomes: xxx
       time: xxx
       height: xxx
       message: xxx
       permissions: xxx
       permissiongroups: xxx
       exclusive: xxx
       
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

- **tool:** is the weapon that must be used. It can be pretty much any value from the [[Material and Creature Values|Material-and-Creature-Values]] page. It defaults to **ANY** (note: tool has no meaning for a _SPECIAL_ event). There are a few special cases worth mentioning though:
  - If any tool is acceptable, use the value **ANY**
  - If you want the player to use an empty hand, set the value to **AIR**
  - If you want to specify multiple different tools, use the list syntax, e.g. _[ANY_SWORD, DIAMOND_SPADE]_
  - If the original block is a creature, you can set what it drops if killed by another creature (e.g. _CREATURE_SKELETON_) or by another means (e.g. _DAMAGE_FIRE_)
  - You 

- **drop:** is what block you want to be dropped. It can be any block, item or creature. Defaults to **DEFAULT** if not specified.

- **world:** specifies which worlds this applies to. This is **_OPTIONAL_**, and by default drops occur in all worlds.
  - You can also use the list syntax to specify multiple worlds, e.g. _[worlda, worldb]_

- **color:** lets you set the data value of the dropped item. See the [[Color and Data Values|Color-and-Data-Values]] page.

- **quantity:** lets you set how many items you want to be dropped. This is **_OPTIONAL_** and defaults to 1.
  - You can also set a range of values for a randomized quantity, e.g. _quantity: 3-5__

- **damage:** lets you set how much damage the event does to the tool you are holding. This is **_OPTIONAL_** and defaults to 1.
  - This value only applies to tools and armour, things such as dyes will not change colour.

- **chance:** lets you set a probability for the drop to occur as a percentage. This is **_OPTIONAL_** and defaults to 100. You can also set values less than 1%, e.g 0.001 for a tenth of a percent.

- other parameters will be described later....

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
