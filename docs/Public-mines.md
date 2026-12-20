| [← Previous: History](History.md) | Page 12 of 120 · Modules | [Next: Ranks, prestiges and rebirths →](Ranks-prestiges-and-rebirths.md) |
|:---|:---:|---:|

Public mines: definition, resetting, holograms, effects, access rules, admin commands and the /mines menu.

Module id `mines` in `config.yml` · config `mines.yml`, `mines/example.yml`

- Shapes: CUBOID, SPHERE, CYLINDER. Reset modes: INSTANT, GRADUAL, REGROW, WAVE.
- Reset on a timer or a percent mined. Holograms, potion effects, fly, rank or prestige or permission access.
- Create with `/mine wizard`, or with the wand and `/mine create <name>`. Import a WorldGuard region with `/mine import`.
- Each mine is one file in `mines/`.

## Commands



| Command                                              | Aliases             | Permission               | Notes                                  |
|------------------------------------------------------|---------------------|--------------------------|----------------------------------------|
| `/mine`                                              | /mines, /warp-mines | \-                       | Main command (commands.yml key `mine`) |
| `/mine wand`                                         |                     | `appleprison.mine.admin` | players only                           |
| `/mine pos1`                                         |                     | `appleprison.mine.admin` | players only                           |
| `/mine pos2`                                         |                     | `appleprison.mine.admin` | players only                           |
| `/mine wizard`                                       |                     | `appleprison.mine.admin` | players only                           |
| `/mine create <name>`                                |                     | `appleprison.mine.admin` | players only                           |
| `/mine redefine <mine>`                              |                     | `appleprison.mine.admin` | players only                           |
| `/mine delete <mine>`                                |                     | `appleprison.mine.admin` |                                        |
| `/mine list`                                         |                     | `appleprison.mine.admin` |                                        |
| `/mine reload`                                       |                     | `appleprison.mine.admin` |                                        |
| `/mine info <mine>`                                  |                     | `appleprison.mine.admin` |                                        |
| `/mine clone <source> <new>`                         |                     | `appleprison.mine.admin` | players only                           |
| `/mine tp <mine>`                                    |                     | `appleprison.mine.tp`    | players only                           |
| `/mine reset <mine\|all>`                             |                     | `appleprison.mine.admin` |                                        |
| `/mine setspawn <mine>`                              |                     | `appleprison.mine.admin` | players only                           |
| `/mine hologram <mine> [remove]`                     |                     | `appleprison.mine.admin` | players only                           |
| `/mine addblock <mine> <material> <weight>`          |                     | `appleprison.mine.admin` |                                        |
| `/mine removeblock <mine> <material>`                |                     | `appleprison.mine.admin` |                                        |
| `/mine setprice <mine> <material> <price>`           |                     | `appleprison.mine.admin` |                                        |
| `/mine settimer <mine> <seconds>`                    |                     | `appleprison.mine.admin` |                                        |
| `/mine setpercent <mine> <percent>`                  |                     | `appleprison.mine.admin` |                                        |
| `/mine setpacket <mine> <true\|false>`                |                     | `appleprison.mine.admin` |                                        |
| `/mine setmode <mine> <INSTANT\|GRADUAL\|REGROW\|WAVE>` |                     | `appleprison.mine.admin` |                                        |
| `/mine setshape <mine> <CUBOID\|SPHERE\|CYLINDER>`     |                     | `appleprison.mine.admin` |                                        |
| `/mine setpermission <mine> <permission\|none>`       |                     | `appleprison.mine.admin` |                                        |
| `/mine setrank <mine> <rank\|none>`                   |                     | `appleprison.mine.admin` |                                        |
| `/mine setprestige <mine> <prestige>`                |                     | `appleprison.mine.admin` |                                        |
| `/mine rename <mine> <display name...>`              |                     | `appleprison.mine.admin` |                                        |
| `/mine fly <mine> <true\|false>`                      |                     | `appleprison.mine.admin` |                                        |
| `/mine effect <mine> <effect\|clear> [amplifier]`     |                     | `appleprison.mine.admin` |                                        |
| `/mine prices <mine>`                                |                     | `appleprison.mine.admin` | players only                           |
| `/mine import <name> <worldguard-region>`            |                     | `appleprison.mine.admin` | players only                           |
| `/mine panel <mine>`                                 |                     | `appleprison.mine.admin` | players only                           |



## Configuration: `mines.yml`

Keys from the default `mines.yml`, with the comment written above each key. See [Default files](File-mines-yml.md) for the full file.



| Key                                 | Default                                                      | What it does                                                                                                                                                                                                                           |
|-------------------------------------|--------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `reset`                             | `(section)`                                                  | Global mine settings. Every mine has its own file in mines/ (create them in-game with /mine wand + /mine create, or the Area Wizard). Supported shapes: CUBOID, SPHERE, CYLINDER Supported reset modes: INSTANT, GRADUAL, REGROW, WAVE |
| `reset.blocks-per-tick`             | `50000`                                                      | Blocks placed per tick across all resetting mines (GRADUAL / WAVE modes). Lower = smoother, higher = faster.                                                                                                                           |
| `reset.regrow-seconds`              | `15`                                                         | Seconds before a mined block regrows in REGROW mode.                                                                                                                                                                                   |
| `reset.broadcast`                   | `MINE`                                                       | Who sees the reset message: MINE (players in that mine), WORLD, SERVER or NONE                                                                                                                                                         |
| `reset.teleport-players`            | `true`                                                       | Teleport players standing in a mine to its spawn before it refills.                                                                                                                                                                    |
| `reset.warning-seconds`             | `[30, 10, 5]`                                                | Seconds before reset to warn players inside the mine (when broadcast-reset is enabled).                                                                                                                                                |
| `hologram`                          | `(section)`                                                  |                                                                                                                                                                                                                                        |
| `hologram.lines`                    | `(section)`                                                  | Placeholders: {mine} {percent} {remaining} {volume} {time} {bar}                                                                                                                                                                       |
| `hologram.resetting-text`           | `"&#FF6B6BResetting..."`                                     |                                                                                                                                                                                                                                        |
| `hologram.scale`                    | `1.3`                                                        |                                                                                                                                                                                                                                        |
| `hologram.shadow`                   | `true`                                                       |                                                                                                                                                                                                                                        |
| `hologram.background`               | `"#50000000"`                                                |                                                                                                                                                                                                                                        |
| `hologram.update-ticks`             | `20`                                                         |                                                                                                                                                                                                                                        |
| `warp-menu`                         | `(section)`                                                  |                                                                                                                                                                                                                                        |
| `warp-menu.title`                   | `"<dark_gray>Mines"`                                         |                                                                                                                                                                                                                                        |
| `warp-menu.rows`                    | `6`                                                          |                                                                                                                                                                                                                                        |
| `warp-menu.bedrock-content`         | `"Pick a mine to teleport to."`                              |                                                                                                                                                                                                                                        |
| `warp-menu.filler`                  | `{material: BLACK_STAINED_GLASS_PANE, name: " "}`            |                                                                                                                                                                                                                                        |
| `warp-menu.unlocked`                | `(section)`                                                  |                                                                                                                                                                                                                                        |
| `warp-menu.unlocked.material`       | `STONE`                                                      |                                                                                                                                                                                                                                        |
| `warp-menu.unlocked.use-mine-block` | `true`                                                       |                                                                                                                                                                                                                                        |
| `warp-menu.unlocked.name`           | `"{mine}"`                                                   |                                                                                                                                                                                                                                        |
| `warp-menu.unlocked.lore`           | `["<muted>Mined: <white>{percent}", "<muted>Reset in: <whi…` |                                                                                                                                                                                                                                        |
| `warp-menu.locked`                  | `(section)`                                                  |                                                                                                                                                                                                                                        |
| `warp-menu.locked.material`         | `BARRIER`                                                    |                                                                                                                                                                                                                                        |
| `warp-menu.locked.name`             | `"{mine}"`                                                   |                                                                                                                                                                                                                                        |
| `warp-menu.locked.lore`             | `["<error>Locked", "<muted>Required rank: <white>{rank}"]`   |                                                                                                                                                                                                                                        |
| `wand`                              | `(section)`                                                  | Texture of the /mine wand (resource pack model + Geyser custom-model-data).                                                                                                                                                            |
| `wand.model`                        | `"appleprison:mine_wand"`                                    |                                                                                                                                                                                                                                        |
| `wand.custom-model-data`            | `9319`                                                       |                                                                                                                                                                                                                                        |



## Configuration: `mines/example.yml`

Keys from the default `mines/example.yml`, with the comment written above each key. See [Default files](File-mines-example-yml.md) for the full file.



| Key                 | Default                                                      | What it does                                                                                                                                                              |
|---------------------|--------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `display-name`      | `"<green>Mine A"`                                            | Example mine file (this file named "example" is never loaded). Mines are normally created in-game: /mine wand -\> select two corners -\> /mine create a -\> /mine panel a |
| `world`             | `world`                                                      |                                                                                                                                                                           |
| `min`               | `{x: 0, y: 40, z: 0}`                                        |                                                                                                                                                                           |
| `max`               | `{x: 30, y: 70, z: 30}`                                      |                                                                                                                                                                           |
| `spawn`             | `{world: world, x: 15.5, y: 71, z: -2.5, yaw: 0, pitch: 20}` |                                                                                                                                                                           |
| `palette`           | `(section)`                                                  | block: weight (relative chance)                                                                                                                                           |
| `palette.STONE`     | `60`                                                         |                                                                                                                                                                           |
| `palette.COAL_ORE`  | `25`                                                         |                                                                                                                                                                           |
| `palette.IRON_ORE`  | `10`                                                         |                                                                                                                                                                           |
| `palette.GOLD_ORE`  | `5`                                                          |                                                                                                                                                                           |
| `prices`            | `(section)`                                                  | Optional sell prices for this mine only (otherwise mining.yml prices are used).                                                                                           |
| `prices.GOLD_ORE`   | `40`                                                         |                                                                                                                                                                           |
| `reset`             | `(section)`                                                  |                                                                                                                                                                           |
| `reset.interval`    | `600`                                                        | seconds, 0 = only by percent                                                                                                                                              |
| `reset.percent`     | `75`                                                         | reset when this much is mined, 0 = never                                                                                                                                  |
| `reset.mode`        | `GRADUAL`                                                    | GRADUAL or INSTANT                                                                                                                                                        |
| `access`            | `(section)`                                                  |                                                                                                                                                                           |
| `access.permission` | `""`                                                         |                                                                                                                                                                           |
| `access.rank`       | `a`                                                          | minimum rank id (prestiged players always have access)                                                                                                                    |
| `access.prestige`   | `0`                                                          |                                                                                                                                                                           |
| `effects`           | `["haste:1", "night_vision:0"]`                              |                                                                                                                                                                           |
| `fly`               | `false`                                                      |                                                                                                                                                                           |
| `hologram`          | `(section)`                                                  |                                                                                                                                                                           |
| `hologram.enabled`  | `true`                                                       |                                                                                                                                                                           |
| `hologram.location` | `{world: world, x: 15.5, y: 74, z: -2.5}`                    |                                                                                                                                                                           |

---

| [← Previous: History](History.md) | Page 12 of 120 · Modules | [Next: Ranks, prestiges and rebirths →](Ranks-prestiges-and-rebirths.md) |
|:---|:---:|---:|
