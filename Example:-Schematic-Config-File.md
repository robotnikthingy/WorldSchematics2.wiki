These are options which determine where the schematic spawns, how often, whether to include air blocks, and more.

```yaml
#this is an example configuration file for a schematic

#determines where to place the schematic. Options are:
#  ground - the schematic will spawn on the ground
#  anywhere - schematic can spawn anywhere within range of min and max
#  air - schematic will only spawn above ground in the air
#  underground - schematic will only spawn underground
place: ground

#chance out of 10000 of the schematic spawning in a new chunk when a new chunk is created.
#for large structures its recommended to keep this low
#For something that you want to spawn frequently such as a plant, 1000.0 is recommended
#for something that you want to spawn very infrequently, similar to a village, 10.0 is recommended
#for something very rare, 1 or 0.5 is recommended.
#you may have to experiment to see what works best for you
chance: 10.0

#adjusts the height at which the schematic will be places once a place has been choosen.
#Example: if you had a building schematic with a basement thats 30 blocks high, and you
#only wanted the top 10 blocks to be above-ground, you would put -20 here
#only works if 'place' is set to 'ground'
HeightAdjustment: 0

#these limit where the schematic will spawn height-wise
#the schematic will not spawn higher than maxY, or lower than minY
minY: 1
maxY: 256

#whether to randomly rotate the schematic
randomrotate: true

#sets whether the schematic will only spawn in certain biomes. If set to false, the schematic
#will spawn in any biome
restrictbiomes: false

#if 'restrictbiomes' is set to true, then the schematic will only spawn in these biomes
#you can find a list of biome names here https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/block/Biome.html
biomelist:
  - PLAINS
  - DESERT



#blacklist of blocks which the schematic will not spawn on
#if WhiteListMode is set to true, then this acts as a whitelist instead
#Use block names from the Spigot material list found here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
#if empty then this wont be checked
blacklist: []

#example blacklist where schematic will not spawn over lava or water
#blacklist:
#  - STATIONARY_LAVA
#  - STATIONARY_WATER

#turns the blacklist into a whitelist
whitelistmode: false

#whether to paste air blocks from the schematic. If set to false, air blocks wont be pasted
pasteair: true

#the maximum numbers of times this schematic can be spawned in the world
#if set to 0, it has no limit
maxspawns: 0

#the number of times this schematic has spawned in the world. used to keep track of maxspawns
TimesSpawned: 0
```