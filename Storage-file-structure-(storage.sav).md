The goal is to figure out how storage data is saved so that one can reliably mod the file.

The samples in the repo have a single item in the storage so that we can map the values for each type of item. Hex Workshop bookmarks available as well.

## Item slot orders
![Equipped items](https://raw.github.com/SteffenL/Van-Helsing-game-research/master/Inventory%20slots.jpg)
![Storage slots](https://raw.github.com/SteffenL/Van-Helsing-game-research/master/Storage%20slots.jpg)

## Enums

### Item rarity
- 0: normal
- 1: magic
- 2: rare
- 3: epic
- 4: set
- 5: random

### Item quality
- 0: normal
- 1: cracked
- 2: masterwork

## General structure
Files begin with the following.

```
char Magic[5] // "C2AR\\0"
uint v1
uint v2
char v3
uint Item count
uint Bag/Backpack #
uint Slot #
uint Item ID
```
The meaning of the next values depend on the item type.

## Item-specific structures

### Armor (Quality armor in the sample)

```
uint Defense (points); game seems to round the value
uint Essence capacity; max 50
uint Quantity
uint Count; not sure what the following does
char v1[8][Count]
uint Quality
uint Rarity
char v2[8]; Setting any of these bytes to 1 crashes the game
bool IsIdentified
char v3
char v4[4]; Setting any of these bytes to 1 crashes the game
```

### Essence (Vigorous essence in the sample)
```
uint v1
uint Essence cost
uint Quantity
char v2[4]; Setting any of these bytes to 1 crashes the game
uint Quality
uint Rarity
uint Count; not sure what the following does
char v3[28][Count]
char v4[4]; Setting any of these bytes to 1 crashes the game
bool IsIdentified
char v5
char v6[4]; Setting any of these bytes to 1 crashes the game
```