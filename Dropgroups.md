Dropgroups
==========

Dropgroups allow for more advanced configuration by grouping together particular drops with conditions for the group as a whole.

Some examples:

```
# grouping two drops that you want to always occur together (with a low chance for the group)
    SAND:
        - dropgroup: map_and_compass     # this name doesn't matter, for your reference only
          chance: 0.01
          drops:
              - drop: MAP
              - drop: COMPASS

# dropgroup for a rainy night & another for daytime in the desert
    CREATURE_ZOMBIE:
        - dropgroup: zombie_rainynight
          time: NIGHT
          weather: RAIN
          drops:
              - drop: SLIMEBALL   # zombies are perhaps slimey on a rainy night?

        - dropgroup: zombie_dayindesert
          time: DAY
          biome: DESERT
          chance: 50%
          drops:
              - drop: DEAD_BUSH   # perhaps zombies think the deadbush will ward off the sunlight?      
```

Notes:

- dropgroups must have a name, the name doesn't matter.

- all *conditions* should work within the dropgroup, all *actions* need to be applied to the drops within.

- be careful with indentation - note that the individual drops need to be indented from the "drops" option.

- drops within a dropgroup can use any conditions and/or actions as per normal.

- a dropgroup cannot contain another dropgroup.