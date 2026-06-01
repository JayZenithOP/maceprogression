# MaceProgression — Minecraft Mace Progression Plugin

A high-performance Paper plugin built for Minecraft 1.21.11. Players compete in arena PvP, climbing through custom maces with enhanced stats. On death, progress is completely erased.

---

## 🚀 Features

* **Multi-Stage Mace Progression**: Automatically advances weapon states upon reaching configured player kill quotas.
* **Unbreakable & Custom Enchantments**: Designed specifically using modern 1.21.11 mace meta properties like `DENSITY` and `WIND_BURST`.
* **State Encryption (Anti-Cheat / Griefing protection)**: Automatically safeguards items from dropping, placing in chests, hoppers, barrels, frames, or getting lost in lava/fire pools.
* **Asynchronous Save Operations**: Auto-saves dirty user metrics to `players.yml` asynchronously, fully supporting **100+ concurrent players** without ticking spikes.
* **Comprehensive Backwards/Recovery Hooks**: In case a progression item goes missing, it's auto-restored upon join, respawning, or by using `/macegive`.

---

## 🛠️ Stages blueprint


### Stage 1 — Starter Mace (§fStarter Mace)
* **Requirements**: **1** active kills to level up
* **Attributes**: Unbreakable: `true`
* **Custom Enchantments**:
  * None
* **Lore Lines**:
  * `§7The journey begins here.`
  * `§eKill 1 player to upgrade.`


### Stage 2 — Stone Mace (§7Stone Mace)
* **Requirements**: **1** active kills to level up
* **Attributes**: Unbreakable: `true`
* **Custom Enchantments**:
  * `DENSITY level 1`
* **Lore Lines**:
  * `§7Heavier than wood, harder than dirt.`
  * `§eKill 1 more player to upgrade.`


### Stage 3 — Gold Mace (§6Gold Mace)
* **Requirements**: **2** active kills to level up
* **Attributes**: Unbreakable: `true`
* **Custom Enchantments**:
  * `DENSITY level 2`
  * `WIND_BURST level 1`
* **Lore Lines**:
  * `§7Lined with precious material.`
  * `§eKill 2 more players to upgrade.`


### Stage 4 — Diamond Mace (§bDiamond Mace)
* **Requirements**: **5** active kills to level up
* **Attributes**: Unbreakable: `true`
* **Custom Enchantments**:
  * `DENSITY level 4`
  * `WIND_BURST level 2`
* **Lore Lines**:
  * `§7An elite diamond core construct.`
  * `§eKill 5 more players to upgrade.`


### Stage 5 — GOD Mace (§c§lGOD MACE)
* **Requirements**: **0** active kills to level up
* **Attributes**: Unbreakable: `true`
* **Custom Enchantments**:
  * `DENSITY level 5`
  * `WIND_BURST level 5`
  * `UNBREAKING level 3`
  * `MENDING level 1`
* **Lore Lines**:
  * `§6The legendary conqueror. Unstoppable.`
  * `§c§lMAXIMUM STAGE ACTIVE`


---

## ⚙️ Commands & Permissions

### Commands
| Command | Permission | Description |
|---|---|---|
| `/mace` | None (Everyone) | Displays current active stage, completed kills & requirements remaining before upgrade. |
| `/macegive` | None (Everyone) | Clears and regenerates the current active stage mace, restoring it immediately if missing. |
| `/maceprogression reset <player>` | `maceprogression.admin` | Administrative operation to clear, erase, and reset a user back to stage 1. |

### Permissions
* `maceprogression.admin` - Grants permissions to clear states and configure/execute administrative actions. Default: Op.

---

## 📦 Compilation & Setup

To compile the source code yourself:
1. Extract this folder.
2. Run `mvn clean package` using Java 21 and Maven.
3. Once completed, fetch the compiled `maceprogression-1.0.0.jar` inside the `target/` folder.
4. Hot-load or upload inside your Spigot/Paper `plugins/` folder.
