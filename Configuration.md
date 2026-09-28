### Default File
The config file is a .json file named "attributeModifiers.json", it cannot be edited in-game and must be edited with an external program like notepad++.

It contains a bunch of default examples:
```json
{
  "minecraft:diamond_hoe": {
    "maxHealth": 10.0,
    "followRange": 60.0,
    "knockbackResistance": 2.0,
    "movementSpeed": 0.7,
    "flyingSpeed": 0.15,
    "attackDamage": 10.0,
    "attackSpeed": 2.0,
    "armor": 2.0,
    "armorToughness": 1.0,
    "luck": 5.0,
    "durability": 50052,
    "stackSize": 4
  },
  "minecraft:dye:3": {
    "movementSpeed": 1.2,
    "attackDamage": 3.0
  },
  "minecraft:iron_sword": {
    "maxHealth": 10.0,
    "durability": 1050,
    "stackSize": 5,
    "enchantability": 200
  },
  "minecraft:diamond_chestplate": {
    "armor": 100.0,
    "armorToughness": 10.0
  },
  "minecraft:iron_pickaxe": {
    "durability": 420,
    "efficiency": 100.0,
    "enchantability": 100,
    "harvestLevel": 5
  },
  "minecraft:diamond_pickaxe": {
    "movementSpeed": 1.1,
    "attackDamage": -1.0,
    "attackSpeed": -1.0
  },
  "minecraft:dye:11": {
    "attackDamage": 1.0
  },
  "minecraft:wppl:3": {
    "attackDamage": 10
  },
  "minecraft:diamond_sword": {
    "maxHealth": 10.0,
    "attackDamage": -1.0,
    "armor": 5.0,
    "luck": 5.0
  }
}
```

### Attributes
```
float maxHealth
float followRange
float knockbackResistance
float movementSpeed
float flyingSpeed
float attackDamage
float attackSpeed
float armor
float armorToughness
float luck
int durability
int stackSize
float efficiency
int enchantability
int harvestLevel
```

This can be read as: "DataType AttributeName"

If I'm reading this and I want to modify the Efficiency attribute of the Iron Pickaxe, I would see that for Efficiency the AttributeName is "efficiency" and that its DataType is "float" ([have a quick read about types](https://www.geeksforgeeks.org/java/java-data-types/))·

I would write a json entry like this:

```
"minecraft:iron_pickaxe": {
    "efficiency": 100.0
  }
```
while respecting json rules and the data type. This makes the pickaxe mine pretty fast.

### Rules

You can add as many unique attributes as you want, but you can't repeat them.

For metadata do ModID:ItemID:MetadataNumber. See examples for reference.

Negative values will work, but not for Attack Damage, Flying Speed, Stack Size, and Follow Range attributes.

Movement Speed and Attack Speed attribute are percentages, a value of 1.1 gives the player +110% speed, a value of -0.6 -60% speed and so on.

For Attack Speed a value of 0.67 (-67%) equals 1.6 attack speed (average speed). I know its quirky, but it works so I'm letting it be for now.

A value of 0 removes the attribute. To remove Attack Damage, Flying Speed, or Follow Range attributes use -1 or any negative value.