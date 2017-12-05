One of the major uses of Markers is using them to Spawn Sub-Schematics which spawn at the location of the Marker when the original Schematic is spawned. This allows you to 'chain' multiple schematics together, allowing for complex procedurally generated structures similar to Mineshafts or Strongholds, each one being different from the other.

The Markers will be used as a guide for spawning the Sub Schematics. When a Sub-Schematic is spawned, the origin  point of the Sub-Schematic (usually determined be where you used the copy command in relation to the Schematic when saved using WorldEdit) will be pasted where the marker is located.

Here is an Example Config 
```yaml
Blocks:
  Marker1_Top:
    type: marker
    subtype: none
    x: 7
    y: 6
    z: 7
    properties: 
    schematics:
      tower_dungeon_spawner_room: #name of the schematic you want spawned at this marker
        chance: 100 #chance of this schematic being spawned here.
        rotation: 90 #rotation of the schematic. this is optional
        skipChecks: false #whether worldschematics should skip checking the spawning requirements defined in the schematics config file. this is optional
      tower_dungeon_treasure_room:
        chance: 50
        rotation: 0
      tower_dungeon_empty_room:
        chance: 50
      NO_SCHEMATIC: #if this is chosen, then no schematic is spawned at this marker
        chance: 50

```

**rest in progress