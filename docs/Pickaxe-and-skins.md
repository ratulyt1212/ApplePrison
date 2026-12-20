| [← Previous: Ranks, prestiges and rebirths](Ranks-prestiges-and-rebirths.md) | Page 14 of 120 · Modules | [Next: Enchants →](Enchants.md) |
|:---|:---:|---:|

The prison pickaxe item: data, lore rendering, levels/xp, skins, soulbound protection and dupe detection.

Module id `pickaxes` in `config.yml` · config `pickaxe.yml`, `skins.yml`

- Pickaxe levels from mining XP. Soulbound, so it is kept on death.
- Skins change the model and can give multipliers. 12 skins by default.
- `/pickaxe slot <1-9|off>` locks the pickaxe to a hotbar slot.

## Commands



| Command                                   | Aliases       | Permission                  | Notes                                     |
|-------------------------------------------|---------------|-----------------------------|-------------------------------------------|
| `/skins`                                  | /pickaxeskins | \-                          | Main command (commands.yml key `skins`)   |
| `/pickaxe`                                | /pick         | \-                          | Main command (commands.yml key `pickaxe`) |
| `/pickaxe reload`                         |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe give <player>`                  |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe create <player> [material]`     |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe convert`                        |               | `appleprison.admin.pickaxe` | players only                              |
| `/pickaxe setlevel <player> <level>`      |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe addxp <player> <amount>`        |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe setxp <player> <amount>`        |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe unsoulbind`                     |               | `appleprison.admin.pickaxe` | players only                              |
| `/pickaxe slot <1-9\|off>`                 |               | `appleprison.pickaxe.slot`  | players only                              |
| `/pickaxe clear <player> [keep-starting]` |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe skin <player> <skin>`           |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe setskin <player> <skin\|none>`   |               | `appleprison.admin.pickaxe` |                                           |



## Configuration: `pickaxe.yml`

Keys from the default `pickaxe.yml`, with the comment written above each key. See [Default files](File-pickaxe-yml.md) for the full file.



| Key                                | Default                                                      | What it does                                                                                            |
|------------------------------------|--------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| `item`                             | `(section)`                                                  | The prison pickaxe.                                                                                     |
| `item.material`                    | `DIAMOND_PICKAXE`                                            |                                                                                                         |
| `item.allowed-materials`           | `[WOODEN_PICKAXE, STONE_PICKAXE, IRON_PICKAXE, GOLDEN_PICK…` | Materials a skin may switch the pickaxe to.                                                             |
| `item.unbreakable`                 | `true`                                                       |                                                                                                         |
| `item.name`                        | `"<brand><bold>{owner}'s Pickaxe</bold></brand> <dark_gray…` | {owner} {level} {max-level} {blocks} {xp} {xp-needed} {progress} {percent} {skin}                       |
| `item.lore`                        | `(section)`                                                  |                                                                                                         |
| `item.enchant-line`                | `"<dark_gray>▪ {color}{name} <white>{level}"`                |                                                                                                         |
| `item.ascension-suffix`            | `" <light_purple>{stars}"`                                   |                                                                                                         |
| `item.no-enchants`                 | `"<dark_gray>No enchants yet"`                               |                                                                                                         |
| `item.roman-numerals`              | `false`                                                      |                                                                                                         |
| `item.lore-refresh-ms`             | `1000`                                                       | Lore with the live block counter refreshes at most this often (milliseconds).                           |
| `starting-enchants`                | `(section)`                                                  | Enchant levels a new pickaxe starts with.                                                               |
| `starting-enchants.efficiency`     | `5`                                                          |                                                                                                         |
| `starting-enchants.fortune`        | `1`                                                          |                                                                                                         |
| `first-join`                       | `(section)`                                                  |                                                                                                         |
| `first-join.give-pickaxe`          | `true`                                                       |                                                                                                         |
| `first-join.slot`                  | `0`                                                          |                                                                                                         |
| `levels`                           | `(section)`                                                  |                                                                                                         |
| `levels.max`                       | `500`                                                        |                                                                                                         |
| `levels.xp-required`               | `"250 * pow(level, 1.45)"`                                   | XP needed to go from {level} to the next level.                                                         |
| `levels.xp-per-block`              | `1`                                                          |                                                                                                         |
| `levels.exp-sources`               | `(section)`                                                  | Multipliers for each XP source (set to 0 to disable XP from that source).                               |
| `levels.exp-sources.manual`        | `1.0`                                                        |                                                                                                         |
| `levels.exp-sources.area-enchants` | `1.0`                                                        |                                                                                                         |
| `levels.exp-sources.autominer`     | `1.0`                                                        |                                                                                                         |
| `levels.exp-sources.api`           | `1.0`                                                        |                                                                                                         |
| `levels.show-on-exp-bar`           | `true`                                                       | Shows pickaxe level/progress on the vanilla XP bar while held (client-side only, real XP is untouched). |
| `levels.level-up-sound`            | `"entity.player.levelup 1 1.6"`                              |                                                                                                         |
| `levels.rewards`                   | `(section)`                                                  |                                                                                                         |
| `levels.rewards.every`             | `(section)`                                                  |                                                                                                         |
| `levels.rewards.at`                | `(section)`                                                  |                                                                                                         |
| `protection`                       | `(section)`                                                  |                                                                                                         |
| `protection.prevent-drop`          | `true`                                                       | Soulbound: the pickaxe can't be dropped or put in chests and is kept on death.                          |
| `protection.prevent-storing`       | `true`                                                       |                                                                                                         |
| `protection.keep-on-death`         | `true`                                                       |                                                                                                         |
| `protection.prevent-despawn`       | `true`                                                       |                                                                                                         |
| `protection.prevent-other-pickup`  | `true`                                                       |                                                                                                         |
| `protection.dupe-detection`        | `true`                                                       | Removes copies of the same pickaxe (same unique id) from an inventory and alerts staff.                 |
| `sounds`                           | `(section)`                                                  |                                                                                                         |
| `sounds.skin-equip`                | `ITEM_ARMOR_EQUIP_DIAMOND`                                   |                                                                                                         |
| `sounds.skin-unlock`               | `ENTITY_PLAYER_LEVELUP`                                      |                                                                                                         |
| `sounds.error`                     | `ENTITY_VILLAGER_NO`                                         |                                                                                                         |



## Configuration: `skins.yml`

Keys from the default `skins.yml`, with the comment written above each key. See [Default files](File-skins-yml.md) for the full file.



| Key                                | Default                                                      | What it does                                                                                                                                                                                                                                                     |
|------------------------------------|--------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `default-skin`                     | `""`                                                         | Pickaxe skins. Each one uses the ApplePrison resource pack (resourcepack/ in the download): model: item model id (1.21.4+ clients) custom-model-data: fallback for older clients and Geyser mappings Unlock with a permission or buy them with a currency. Skin… |
| `skins`                            | `(section)`                                                  |                                                                                                                                                                                                                                                                  |
| `skins.seedling`                   | `(section)`                                                  |                                                                                                                                                                                                                                                                  |
| `skins.seedling.display`           | `"<green>Seedling"`                                          |                                                                                                                                                                                                                                                                  |
| `skins.seedling.material`          | `DIAMOND_PICKAXE`                                            |                                                                                                                                                                                                                                                                  |
| `skins.seedling.model`             | `"appleprison:seedling_pickaxe"`                             |                                                                                                                                                                                                                                                                  |
| `skins.seedling.custom-model-data` | `9001`                                                       |                                                                                                                                                                                                                                                                  |
| `skins.seedling.cost`              | `{currency: gems, amount: 0}`                                |                                                                                                                                                                                                                                                                  |
| `skins.seedling.required-level`    | `1`                                                          |                                                                                                                                                                                                                                                                  |
| `skins.seedling.description`       | `["<gray>A sprouting twig with a leaf on top."]`             |                                                                                                                                                                                                                                                                  |
| `skins.seedling.bedrock-icon`      | `"textures/appleprison/seedling_pickaxe"`                    |                                                                                                                                                                                                                                                                  |
| `skins.orchard`                    | `(section)`                                                  |                                                                                                                                                                                                                                                                  |
| `skins.orchard.display`            | `"<dark_green>Orchard"`                                      |                                                                                                                                                                                                                                                                  |
| `skins.orchard.material`           | `DIAMOND_PICKAXE`                                            |                                                                                                                                                                                                                                                                  |
| `skins.orchard.model`              | `"appleprison:orchard_pickaxe"`                              |                                                                                                                                                                                                                                                                  |
| `skins.orchard.custom-model-data`  | `9002`                                                       |                                                                                                                                                                                                                                                                  |
| `skins.orchard.cost`               | `{currency: gems, amount: 500}`                              |                                                                                                                                                                                                                                                                  |
| `skins.orchard.required-level`     | `10`                                                         |                                                                                                                                                                                                                                                                  |
| `skins.orchard.description`        | `["<gray>Carved from an old apple tree."]`                   |                                                                                                                                                                                                                                                                  |
| `skins.orchard.bedrock-icon`       | `"textures/appleprison/orchard_pickaxe"`                     |                                                                                                                                                                                                                                                                  |
| `skins.crimson`                    | `(section)`                                                  |                                                                                                                                                                                                                                                                  |
| `skins.crimson.display`            | `"<red>Crimson Apple"`                                       |                                                                                                                                                                                                                                                                  |
| `skins.crimson.material`           | `DIAMOND_PICKAXE`                                            |                                                                                                                                                                                                                                                                  |
| `skins.crimson.model`              | `"appleprison:crimson_pickaxe"`                              |                                                                                                                                                                                                                                                                  |
| `skins.crimson.custom-model-data`  | `9003`                                                       |                                                                                                                                                                                                                                                                  |
| `skins.crimson.cost`               | `{currency: gems, amount: 2500}`                             |                                                                                                                                                                                                                                                                  |
| `skins.crimson.required-level`     | `25`                                                         |                                                                                                                                                                                                                                                                  |
| `skins.crimson.description`        | `["<gray>Polished like a ripe red apple."]`                  |                                                                                                                                                                                                                                                                  |
| `skins.crimson.bedrock-icon`       | `"textures/appleprison/crimson_pickaxe"`                     |                                                                                                                                                                                                                                                                  |
| `skins.…`                          | `(section)`                                                  | 9 more entries in the same shape: golden, cider, frost, ember, void, aurora, celestial, molten, crystal                                                                                                                                                          |
| `menu`                             | `(section)`                                                  |                                                                                                                                                                                                                                                                  |
| `menu.title`                       | `"<dark_gray>Pickaxe skins"`                                 |                                                                                                                                                                                                                                                                  |
| `menu.filler`                      | `{material: BLACK_STAINED_GLASS_PANE, name: " "}`            |                                                                                                                                                                                                                                                                  |
| `menu.icons`                       | `(section)`                                                  |                                                                                                                                                                                                                                                                  |
| `menu.icons.equipped`              | `{name: "{skin} <green>(equipped)", lore: ["", "<green>Equ…` |                                                                                                                                                                                                                                                                  |
| `menu.icons.owned`                 | `{name: "{skin}", lore: ["", "<yellow>Click to equip"]}`     |                                                                                                                                                                                                                                                                  |
| `menu.icons.locked`                | `{name: "{skin} <red>(locked)", lore: ["", "<gray>Cost: {c…` |                                                                                                                                                                                                                                                                  |

---

| [← Previous: Ranks, prestiges and rebirths](Ranks-prestiges-and-rebirths.md) | Page 14 of 120 · Modules | [Next: Enchants →](Enchants.md) |
|:---|:---:|---:|
