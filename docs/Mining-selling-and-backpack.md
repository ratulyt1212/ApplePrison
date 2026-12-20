| [← Previous: Enchants](Enchants.md) | Page 16 of 120 · Modules | [Next: AntiCheat and staff →](AntiCheat-and-staff.md) |
|:---|:---:|---:|

The mining pipeline. Every broken mine block - by hand, enchant, bomb or nuke - goes through \#process, which counts it, applies fortune, sells it (autosell) or stores it (backpack/inventory), pays per-block rewards, levels the pickaxe, checks milestones and finally lets enchants roll (direct breaks only).

Module id `mining` in `config.yml` · config `mining.yml`

- Sell prices per block, and per WorldGuard region with `/sellprices region`.
- Autosell, backpack with levels, `/sellall`.
- Virtual breaking and a mining HUD (`/mininghud`).

## Commands



| Command                                  | Aliases      | Permission                 | Notes                                          |
|------------------------------------------|--------------|----------------------------|------------------------------------------------|
| `/stats`                                 | /miningstats | \-                         | Main command (commands.yml key `stats`)        |
| `/mininghud`                             | /hud         | \-                         | Main command (commands.yml key `mininghud`)    |
| `/virtualbreak`                          | /vbreak      | \-                         | Main command (commands.yml key `virtualbreak`) |
| `/virtualbreak exclude <enchant>`        |              | \-                         | players only                                   |
| `/sellall`                               | /sell        | \-                         | Main command (commands.yml key `sellall`)      |
| `/autosell`                              | /as          | \-                         | Main command (commands.yml key `autosell`)     |
| `/backpack`                              | /bp          | \-                         | Main command (commands.yml key `backpack`)     |
| `/sellprices`                            | /prices      | \-                         | Main command (commands.yml key `sellprices`)   |
| `/sellprices edit`                       |              | `appleprison.admin.prices` | players only                                   |
| `/sellprices region <worldguard-region>` |              | `appleprison.admin.prices` | players only                                   |



## Configuration: `mining.yml`

Keys from the default `mining.yml`, with the comment written above each key. See [Default files](File-mining-yml.md) for the full file.



| Key                                 | Default                                                      | What it does                                                                                                                      |
|-------------------------------------|--------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| `require-prison-pickaxe`            | `false`                                                      | Mining, selling, autosell and backpack. Only allow mining in mines with a prison pickaxe.                                         |
| `ignore-creative`                   | `true`                                                       | Creative players break blocks normally (no rewards).                                                                              |
| `enchant-message-cooldown-ms`       | `250`                                                        | Minimum milliseconds between two enchant messages for one player.                                                                 |
| `sell`                              | `(section)`                                                  |                                                                                                                                   |
| `sell.currency`                     | `money`                                                      |                                                                                                                                   |
| `sell.sound`                        | `"entity.experience_orb.pickup 0.6 1.6"`                     |                                                                                                                                   |
| `sell.summary`                      | `(section)`                                                  | Autosell action bar: money and items sold in the last interval-seconds (messages.yml mining.sell-summary).                        |
| `sell.summary.enabled`              | `true`                                                       |                                                                                                                                   |
| `sell.summary.interval-seconds`     | `3`                                                          |                                                                                                                                   |
| `sell.prices`                       | `(section)`                                                  | Price of one item. Mines can override prices in their own file.                                                                   |
| `sell.prices.STONE`                 | `2`                                                          |                                                                                                                                   |
| `sell.prices.COBBLESTONE`           | `1.5`                                                        |                                                                                                                                   |
| `sell.prices.ANDESITE`              | `2.5`                                                        |                                                                                                                                   |
| `sell.prices.DIORITE`               | `2.5`                                                        |                                                                                                                                   |
| `sell.prices.GRANITE`               | `2.5`                                                        |                                                                                                                                   |
| `sell.prices.DEEPSLATE`             | `3`                                                          |                                                                                                                                   |
| `sell.prices.COAL_ORE`              | `8`                                                          |                                                                                                                                   |
| `sell.prices.DEEPSLATE_COAL_ORE`    | `10`                                                         |                                                                                                                                   |
| `sell.prices.COAL`                  | `8`                                                          |                                                                                                                                   |
| `sell.prices.IRON_ORE`              | `15`                                                         |                                                                                                                                   |
| `sell.prices.DEEPSLATE_IRON_ORE`    | `18`                                                         |                                                                                                                                   |
| `sell.prices.RAW_IRON`              | `15`                                                         |                                                                                                                                   |
| `sell.prices.COPPER_ORE`            | `12`                                                         |                                                                                                                                   |
| `sell.prices.RAW_COPPER`            | `12`                                                         |                                                                                                                                   |
| `sell.prices.GOLD_ORE`              | `30`                                                         |                                                                                                                                   |
| `sell.prices.DEEPSLATE_GOLD_ORE`    | `35`                                                         |                                                                                                                                   |
| `sell.prices.RAW_GOLD`              | `30`                                                         |                                                                                                                                   |
| `sell.prices.REDSTONE_ORE`          | `25`                                                         |                                                                                                                                   |
| `sell.prices.LAPIS_ORE`             | `35`                                                         |                                                                                                                                   |
| `sell.prices.DIAMOND_ORE`           | `80`                                                         |                                                                                                                                   |
| `sell.prices.DEEPSLATE_DIAMOND_ORE` | `95`                                                         |                                                                                                                                   |
| `sell.prices.DIAMOND`               | `80`                                                         |                                                                                                                                   |
| `sell.prices.EMERALD_ORE`           | `150`                                                        |                                                                                                                                   |
| `sell.prices.EMERALD`               | `150`                                                        |                                                                                                                                   |
| `sell.prices.NETHER_QUARTZ_ORE`     | `40`                                                         |                                                                                                                                   |
| `sell.prices.QUARTZ_BLOCK`          | `120`                                                        |                                                                                                                                   |
| `sell.prices.COAL_BLOCK`            | `72`                                                         |                                                                                                                                   |
| `sell.prices.IRON_BLOCK`            | `135`                                                        |                                                                                                                                   |
| `sell.prices.GOLD_BLOCK`            | `270`                                                        |                                                                                                                                   |
| `sell.prices.REDSTONE_BLOCK`        | `225`                                                        |                                                                                                                                   |
| `sell.prices.LAPIS_BLOCK`           | `315`                                                        |                                                                                                                                   |
| `sell.prices.DIAMOND_BLOCK`         | `720`                                                        |                                                                                                                                   |
| `sell.prices.EMERALD_BLOCK`         | `1350`                                                       |                                                                                                                                   |
| `sell.prices.OBSIDIAN`              | `500`                                                        |                                                                                                                                   |
| `sell.prices.AMETHYST_BLOCK`        | `900`                                                        |                                                                                                                                   |
| `sell.prices.NETHERITE_BLOCK`       | `5000`                                                       |                                                                                                                                   |
| `sell.prices.PRISMARINE`            | `400`                                                        |                                                                                                                                   |
| `sell.prices.PURPUR_BLOCK`          | `600`                                                        |                                                                                                                                   |
| `sell.prices.END_STONE`             | `300`                                                        |                                                                                                                                   |
| `sell.prices.SEA_LANTERN`           | `1500`                                                       |                                                                                                                                   |
| `drops`                             | `(section)`                                                  | Turn a mined block into a different item (only when not autoselling).                                                             |
| `drops.COAL_ORE`                    | `COAL`                                                       |                                                                                                                                   |
| `drops.IRON_ORE`                    | `RAW_IRON`                                                   |                                                                                                                                   |
| `drops.GOLD_ORE`                    | `RAW_GOLD`                                                   |                                                                                                                                   |
| `drops.DIAMOND_ORE`                 | `DIAMOND`                                                    |                                                                                                                                   |
| `drops.EMERALD_ORE`                 | `EMERALD`                                                    |                                                                                                                                   |
| `drops.COPPER_ORE`                  | `RAW_COPPER`                                                 |                                                                                                                                   |
| `autosell`                          | `(section)`                                                  |                                                                                                                                   |
| `autosell.everyone`                 | `true`                                                       | Every player has autosell (they can toggle it with /autosell). Set false to require appleprison.autosell or the Autosell enchant. |
| `autosell.permission`               | `""`                                                         |                                                                                                                                   |
| `backpack`                          | `(section)`                                                  |                                                                                                                                   |
| `backpack.enabled`                  | `true`                                                       |                                                                                                                                   |
| `backpack.capacity`                 | `"2500 + level * 2500"`                                      |                                                                                                                                   |
| `backpack.upgrade`                  | `(section)`                                                  |                                                                                                                                   |
| `backpack.upgrade.currency`         | `tokens`                                                     |                                                                                                                                   |
| `backpack.upgrade.cost`             | `"25000 * pow(1.35, level)"`                                 |                                                                                                                                   |
| `backpack.upgrade.max-level`        | `50`                                                         |                                                                                                                                   |
| `block-rewards`                     | `(section)`                                                  | Currency given per counted block. Variables: blocks, prestige, rebirth, level (pickaxe)                                           |
| `block-rewards.tokens`              | `"0.5 + rebirth * 0.1"`                                      |                                                                                                                                   |
| `milestones`                        | `(section)`                                                  | Block milestones (total blocks mined by the player).                                                                              |
| `milestones.ip-limit`               | `false`                                                      | One-time 'at' milestones pay only one account per IP address (stops alts from claiming them again).                               |
| `milestones.every`                  | `(section)`                                                  |                                                                                                                                   |
| `milestones.every.100000`           | `["tokens give {player} 10000", "[message]<prefix>Another …` |                                                                                                                                   |
| `milestones.at`                     | `(section)`                                                  |                                                                                                                                   |
| `milestones.at.1000000`             | `["gems give {player} 1000", "[broadcast]<gold>{player} mi…` |                                                                                                                                   |
| `nuke`                              | `(section)`                                                  |                                                                                                                                   |
| `nuke.max-blocks`                   | `2000000`                                                    |                                                                                                                                   |

---

| [← Previous: Enchants](Enchants.md) | Page 16 of 120 · Modules | [Next: AntiCheat and staff →](AntiCheat-and-staff.md) |
|:---|:---:|---:|
