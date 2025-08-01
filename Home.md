# THEROSTIA RPG WIKI
_Working title: "Text RPG v1.0"_

---

## Game Overview
Therostia is a terminal-based, turn-based RPG where you battle monsters, collect loot, and grow stronger.  
Built in Python using clean terminal output and ASCII styling.

---

## Core Mechanics

### Game Loop
- Encounter random enemies
- Choose from 3 actions each turn:
  1. **Attack**
  2. **Use healing potion**
  3. **Open inventory**

### Combat
- Deal base damage + weapon bonus
- Enemy strikes back if still alive
- If HP reaches 0, it's game over

---

## Player Stats

| Stat        | Description                            |
|-------------|----------------------------------------|
| `health`    | Current HP; if it hits 0 = defeat      |
| `MaxHP`     | Your maximum health capacity           |
| `damage`    | Base attack damage (before weapon)     |
| `XP`        | Experience gained from kills           |
| `MaxXP`     | XP needed to level up                  |
| `level`     | Increases stats upon reaching MaxXP    |
| `weapon`    | Equipped weapon affects total damage   |
| `inventory` | Holds all items & weapons you've found |

---

## Weapons

Weapons are stored in `weapons.json` and can have:
- `bonus_damage`: Extra damage added to base
- `element`: Fire, Ice, Dark, etc.
- `rarity`: Common → Legendary

### Example Weapons:

| Name           | Damage | Element   | Rarity     |
|----------------|--------|-----------|------------|
| Fist           | 1      | None      | Common     |
| Wooden Sword   | 2      | None      | Common     |
| Iron Sword     | 5      | None      | Common     |
| Great Axe      | 8      | None      | Uncommon   |
| Bone Sword     | 6      | Dark      | Uncommon   |
| Flame Blade    | 10     | Fire      | Rare       |
| Shadow Katana  | 14     | Dark      | Epic       |
| Doom Reaver    | 18     | Dark      | Legendary  |

---

## Loot

- Enemies drop loot randomly based on their `LootTable`
- Items are added to inventory automatically
- Recent loot is displayed on-screen

---

## Inventory System

- Items are grouped into **Weapons** and **Usables**
- You can equip weapons or use healing potions
- Each item tracks a count (`×3`, etc.)

---

## Item Types

| Type       | Description                        |
|------------|------------------------------------|
| Potions    | Healing items                      |
| Crafting   | Materials for future crafting      |
| Currency   | (future use - gold, gems)          |
| Junk       | Trash, possibly sellable later     |
| Food       | (planned) Temporary buffs          |

---

## Leveling Up

When XP ≥ MaxXP:
- Gain +1 level
- +10 MaxHP, +5 base damage
- XP resets and MaxXP increases by 10

---

## Enemies

- Defined in `enemies.json`
- Each has:
  - `Health`
  - `Damage`
  - `LootTable`
  - `SpawnChance`

---

## Data Files

| File              | Purpose                         |
|-------------------|---------------------------------|
| `weapons.json`    | Weapon definitions              |
| `items/` folder   | Potions, food, crafting, etc.   |
| `enemies.json`    | Enemy stats & loot              |

---

## Coming Soon (Ideas)

- ASCII monster art & intro banners
- Special status effects (burn, poison, etc.)
- Rich text UI (still lightweight)
- Boss fights & dungeon maps
- Save/load support

---


