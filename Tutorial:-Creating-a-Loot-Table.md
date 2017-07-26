Worldschematics 2 allows you to create loot tables which can be used to spawn loot and other items in schematics with chests in them. The loot can be randomized using a weighted chance system, and use items from the plugins MythicMobs and CrackShot.

# Make the Loot Table File

First we need to create a loot table file. Loot Table files should be placed in the LootTables folder in the WorldSchematics2 plugin folder. For this example, we will name this loot table file **MyLootTable.yml**

Here is a template you can use with your loot table

```yaml
Loot:
#loot will go here
    
Options:
  #MaxItems - the maximum amount of items which will be placed in the chest
  #MinItems - the minimum amount of items which will be placed in the chest
  MaxItems: 10
  MinItems: 6

```

# Adding Loot

Now we need to add our loot. In the loot table file, we will go and add a diamond sword

```yaml
Loot:
  SomeItemNameHere: #you can name this part whatever you want
    Type: item
    Material: DIAMOND_SWORD
    Chance: 10
    MinAmount: 1
    MaxAmount: 3
Options:
  #MaxItems - the maximum amount of items which will be placed in the chest
  #MinItems - the minimum amount of items which will be placed in the chest
  MaxItems: 10
  MinItems: 6

```

So lets explain what these options we added do

**SomeItemNameHere:** - this is just used by the plugin to tell it this is a stack of items we are adding. You can name it whatever you want, just make sure its not named the same as another item

**Type:** - This tells the plugin what type of item this is. Since this an item from regular Minecraft, we will put **item** here. Other options include **crackshotitem** and **mythicitem**, which tells the plugin this item is from crackshot of mythicmobs. More on this later.

**Material:** - This determined what the item is. We used **DIAMOND_SWORD** since we want to use a diamond sword. This will accept any item listed in spigots list of Material items here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html

**Chance:** - This determines the chance of this item appearing. This uses a weighted chance system, and since there are no other items in the config right now that means a diamond sword will be be included in the chest 100% of the time.

**MinAmount:** and **MaxAmount**: This determines how many of this item to include in the item stack. It will be anywhere between **MinAmount** and **MaxAmount**


Rest of article still in progress