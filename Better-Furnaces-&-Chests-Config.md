# ⚙️ Configuration Guide

Welcome to the **Better Furnaces & Chests** configuration guide! This document explains how to customize the mod to perfectly fit your playstyle or modpack requirements.

---

## 📂 File Location
### v1.0.0-1.1.0
The configuration file is automatically generated the first time you run the mod. You can find it at:
`[your_minecraft_folder]/config/better-furnaces-and-chests.cfg`

### v1.2.0+
The configuration file is automatically generated the first time you run the mod. You can find it at:
`[your_minecraft_folder]/serverconfig/better-furnaces-and-chests-server.cfg`

> [!TIP]
> Changes made to the config file can be reloaded in-game without restarting using the `/reload` command!

---

## 🧙 Chest Configuration
Each chest tier can be individually customized for capacity, durability, and tool requirements.

| Category | Default Rows | Hardness | Requires Axe? | Axe Tier |
| :--- | :---: | :---: | :---: | :---: |
| **Iron** | 5 | 1.5 | False | 0 |
| **Gold** | 7 | 1.5 | False | 0 |
| **Diamond** | 9 | 1.5 | False | 0 |
| **Netherite** | 11 | 1.5 | False | 0 |

### 🔍 Parameter Breakdown
- **`rows`**: Defines the vertical height of the chest's inventory.
- **`hardness`**: Controls how long it takes to break the block (Vanilla Chest is `2.5`).
- **`requiresAxe`**: If set to `true`, the chest will NOT drop as an item if broken with a fist or incorrect tool.
- **`axeTier`**: Defines the minimum material level required (if `requiresAxe` is true).
- **`enableInputFilter`**: If set to `true`, enables the input filtering panel (v1.3.0+).
- **`enableOutputFilter`**: If set to `true`, enables the output filtering panel (v1.3.0+).

---

## 📦 Furnace Configuration
Boost your smelting efficiency by tweaking the speed multipliers for each furnace tier.

| Category | Speed Multiplier | Hardness | Items Consumed | Output Multiplier | Requires Pickaxe? | Pickaxe Tier |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Iron** | 2.0x | 1.5 | 1 | 1 | False | 0 |
| **Gold** | 3.0x | 1.5 | 1 | 1 | False | 0 |
| **Diamond** | 4.0x | 1.5 | 1 | 1 | False | 0 |
| **Netherite** | 8.0x | 1.5 | 1 | 1 | False | 0 |

### 🔍 Parameter Breakdown
- **`speed`**: The smelting efficiency multiplier. (e.g., `2.0` means it smelts items twice as fast as a vanilla furnace).
- **`hardness`**: Breaking time (Vanilla Furnace is `3.5`).
- **`itemsConsumed`**: Number of items consumed from the input slot per smelting operation.
- **`outputMultiplier`**: Multiplier for the result of the smelting operation.
- **`requiresPickaxe`**: If set to `true`, a pickaxe is required to retrieve the block.
- **`pickaxeTier`**: Defines the minimum material level required.

---

## 🛠️ Tier Reference Table
When setting tool tiers, use the following integer values:

| Value | Material Level |
| :---: | :--- |
| `0` | Wood / Gold |
| `1` | Stone |
| `2` | Iron |
| `3` | Diamond |
| `4` | Netherite |

---

> [!WARNING]
> Setting the `rows` value too high for chests might cause GUI issues on smaller monitor resolutions. We recommend staying within the `5` to `11` range for the best experience.
