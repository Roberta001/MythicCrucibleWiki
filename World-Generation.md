The WorldGen feature allows you to configure certain blocks (both vanilla ones and crucible ones), furniture, or other things to be generated in the world.  

This feature can be configured by placing the configs inside `worldgen.yml` in either the MythicMobs plugin folder or any Mythic pack folder.

## worldgen.yml
Blocks to be generated can be added as entries like so in a `CustomBlocks` section:
```yaml
CustomBlocks:
  SpecialBlock:
    Block: TestBlock
    Worlds:
    - world
    Environment: NORMAL
    Chance: 0.2
    Depth:
      Min: -50
      Max: 20
    Vein:
      Count: 1
      Size: 5
    Replace:
    - STONE
    - DEEPSLATE
    Bordering:
    - AIR
    NotBordering:
    - AIR
    Conditions: []
```