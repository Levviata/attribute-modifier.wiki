### Modifying Modded
To modify another mod's items, you must get the ModID:ItemID, this can be seen by enabling advanced tooltips (F3 + H) and hovering any item.

If I wanted to modify Nuclear Tech's Schrabidium Sword, I would hover it and see that its Mod ID is "hbm" and that its Item ID "schrabidium_sword" (together "hbm:schrabidium_sword"). 

This is the location of the item and we can use it to modify it's attributes.

Examples:
```json
{
 "hbm:schrabidium_sword": {
    "attackDamage": 100.0,
    "attackSpeed": -0.5
  }
}
```
This modifies the
- Damage attribute and set it as 100
- Attack speed attribute and sets it a bit faster than the average speed (which is about 0.67)

## Examples

```json
{
  "hbm:titanium_axe": {
    "attackDamage": 10
  },
  "hbm:steel_axe": {
    "attackDamage": 9
  },
  "hbm:desh_axe": {
    "attackDamage": 11
  },
  "hbm:cobalt_axe": {
    "attackDamage": 10.5
  },
  "hbm:cobalt_decorated_axe": {
    "attackDamage": 13.5
  },
  "hbm:starmetal_axe": {
    "attackDamage": 16
  },
  "hbm:schrabidium_axe": {
    "attackDamage": 31
  },
  "hbm:redstone_sword": {
    "attackDamage": 6,
    "maxHealth": 4,
    "movementSpeed": 0.05
  },
  "hbm:big_sword": {
    "attackDamage": 12.5,
    "attackSpeed": -0.75,
    "movementSpeed": -0.25
  },
  "hbm:steel_sword": {
    "attackDamage": 11,
    "attackSpeed": -0.676,
    "armor": 4.0
  }
}
```
This modifies hbm's Nuclear Tech axe damage and tweaks three swords (config from my [modpack](https://github.com/Levviata/Levviatas-Nuclear-Tech-Modpack/releases/tag/2.3))