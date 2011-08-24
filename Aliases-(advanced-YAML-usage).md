Just some examples for now, I'll add more documentation later.

```
CREATURE_ZOMBIE:
    - tool: ALL
      drop: NOTHING
(.... add in all your extra chances of drops here...)
    - tool: ANY
      drop: FEATHER
      toolexcept: &environ [DAMAGE_LAVA, DAMAGE_FIRE, DAMAGE_CONTACT, DAMAGE_DROWNING, DAMAGE_FALL]
      quantity: 1-3
      chance: 20
      world: Aether
    - tool: ANY
      drop: APPLE
      toolexcept: *environ
      quantity: 1-3
      chance: 20
      world: Aether
```

```
otherblocks:
    REDSTONE_ORE:
        - &ironappledesertday
          tool: IRON_PICKAXE
          drop: APPLE
          quantity: 1
          chance: 30
          biome: DESERT
          time: DAY

        - <<: *ironappledesertday
          drop: WOOL
          chance: 20
```

```
aliases:
        - &damageall
          tool: ALL
          drop: AIR
          damageattacker: 1
        - &defaultdrop
          tool: ALL
          drop: DEFAULT
          chance: 5
        - &specitem
          tool: ALL
          drop: DEFAULT
          chance: 100
          exclusive: 1


otherblocks:
#stones
    STONE:
        - <<: *damageall
        - <<: *defaultdrop
        - <<: *specitem
          tool: ANY_SPADE
```

```
    ALIASES:
        - &wrongtool
          tool: ANY
          replacementblock: DEFAULT
          exclusive: wrong
        - &atata
          damageattacker: 20
          tool: ANY
          drop: AIR
          toolexcept: [ANY_SPADE, ANY_AXE, ANY_HOE, ANY_PICKAXE]
          replacementblock: DEFAULT
          message: "WTF! Wrong item... Non RP playing..."
          exclusive: atata
        - &damageall
          tool: ALL
          drop: AIR
          replacementblock: DEFAULT
          message: "Oh, my fingers!"
          damageattacker: 1
        - &defaultdrop
          tool: ALL
          drop: DEFAULT
          chance: 5
        - &specitem
          tool: ALL
          drop: DEFAULT
          chance: 100
          exclusive: 1
        - &dropstone
          tool: ANY_PICKAXE
          drop: COBBLESTONE
          exclusive: 1

    COAL_ORE:
        - <<: *wrongtool
          toolexcept: ANY_PICKAXE
        - <<: *damageall
          damageattacker: 8
        - <<: *atata
        - <<: *dropstone
        - <<: *specitem
          tool: ANY_PICKAXE
          chance: 40
          permissions: race_a.COAL_ORE
        - <<: *specitem
          tool: ANY_PICKAXE
          chance: 60
          permissions: race_h.COAL_ORE
        - <<: *specitem
          tool: ANY_PICKAXE
          chance: 60
          permissions: race_t.COAL_ORE
          - <<: *specitem
          tool: ANY_PICKAXE
          chance: 5
          permissions: race_r.COAL_ORE

#1) With figers - damage attacker, nothing changed with block. (damageall)
#2) On wrong tool - nothing changed with block. (wrongtool)
#3) On pickaxe, each race individual chance to drop, always drops cobblestone.
#4) Kill player else. (Brocken with dirt, sand, fish, seeds, etc)
```


```
aliases:
        - tool: &environ [DAMAGE_ENTITY_EXPLOSION, DAMAGE_FIRE,  DAMAGE_CONTACT, DAMAGE_DROWNING, DAMAGE_FALL, DAMAGE_SUFFOCATION]

otherblocks:
    CREATURE_ZOMBIE:
        - tool: *environ
          drop: NOTHING
          exclusive: 1    # this means that if this drop occurs - none of the others for this creature will.
    # put any other drops here, don't need to put tool except
```


