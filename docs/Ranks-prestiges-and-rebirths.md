| [← Previous: Public mines](Public-mines.md) | Page 13 of 120 · Modules | [Next: Pickaxe and skins →](Pickaxe-and-skins.md) |
|:---|:---:|---:|

Ranks (A-Z by default), infinite formula-based prestiges and requirement-based rebirths.

Module id `progression` in `config.yml` · config `ranks.yml`, `prestiges.yml`, `rebirths.yml`

- Ranks A to Z by default. Rank costs can grow with prestige and rebirth (`prestige`, `rebirth`, `rank` variables).
- Prestiges are endless and use a formula. Rebirths have requirements (5 by default).
- Auto rankup, auto prestige and auto rebirth are perks (`appleprison.autorankup` and so on).

## Commands



| Command          | Aliases           | Permission                      | Notes                                          |
|------------------|-------------------|---------------------------------|------------------------------------------------|
| `/rankup`        | /ru               | \-                              | Main command (commands.yml key `rankup`)       |
| `/maxrankup`     | /rankupmax, /mru  | `appleprison.maxrankup`         | Main command (commands.yml key `maxrankup`)    |
| `/autorankup`    | /aru              | \-                              | Main command (commands.yml key `autorankup`)   |
| `/ranks`         |                   | \-                              | Main command (commands.yml key `ranks`)        |
| `/progression`   | /prog             | \-                              | Main command (commands.yml key `progression`)  |
| `/setrank`       |                   | `appleprison.admin.setrank`     | Main command (commands.yml key `setrank`)      |
| `/prestige`      | /p                | \-                              | Main command (commands.yml key `prestige`)     |
| `/prestige menu` |                   | \-                              | players only                                   |
| `/prestiges`     |                   | \-                              | Main command (commands.yml key `prestiges`)    |
| `/maxprestige`   | /prestigemax, /mp | `appleprison.maxprestige`       | Main command (commands.yml key `maxprestige`)  |
| `/autoprestige`  | /autp             | \-                              | Main command (commands.yml key `autoprestige`) |
| `/prestigetop`   | /ptop             | \-                              | Main command (commands.yml key `prestigetop`)  |
| `/setprestige`   |                   | `appleprison.admin.setprestige` | Main command (commands.yml key `setprestige`)  |
| `/rebirth`       | /rb               | \-                              | Main command (commands.yml key `rebirth`)      |
| `/rebirth menu`  |                   | \-                              | players only                                   |
| `/rebirth auto`  |                   | `appleprison.autorebirth`       | players only                                   |
| `/rebirth info`  |                   | \-                              | players only                                   |
| `/rebirths`      |                   | \-                              | Main command (commands.yml key `rebirths`)     |
| `/setrebirth`    |                   | `appleprison.admin.setrebirth`  | Main command (commands.yml key `setrebirth`)   |



## Configuration: `ranks.yml`

Keys from the default `ranks.yml`, with the comment written above each key. See [Default files](File-ranks-yml.md) for the full file.



| Key                        | Default                                                      | What it does                                                                                                       |
|----------------------------|--------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| `settings`                 | `(section)`                                                  | Ranks in order. The first rank is where new players start. cost uses settings.currency unless a rank sets its own. |
| `settings.currency`        | `money`                                                      |                                                                                                                    |
| `settings.cost-multiplier` | `"1 + prestige * 0.05"`                                      | Ranks get pricier after prestiging. Variables: prestige, rebirth, rank                                             |
| `settings.broadcast`       | `false`                                                      |                                                                                                                    |
| `settings.sound`           | `"entity.player.levelup 1 1.4"`                              |                                                                                                                    |
| `menu`                     | `(section)`                                                  |                                                                                                                    |
| `menu.title`               | `"<dark_gray>Ranks"`                                         |                                                                                                                    |
| `menu.rows`                | `6`                                                          |                                                                                                                    |
| `menu.previous-slot`       | `45`                                                         |                                                                                                                    |
| `menu.next-slot`           | `53`                                                         |                                                                                                                    |
| `menu.max-rankup-slot`     | `49`                                                         |                                                                                                                    |
| `menu.content-slots`       | `[10,11,12,13,14,15,16,19,20,21,22,23,24,25,28,29,30,31,32…` |                                                                                                                    |
| `menu.filler`              | `{material: BLACK_STAINED_GLASS_PANE, name: " "}`            |                                                                                                                    |
| `menu.max-rankup-button`   | `{material: EMERALD_BLOCK, name: "<success><bold>MAX RANKU…` |                                                                                                                    |
| `menu.icons`               | `(section)`                                                  |                                                                                                                    |
| `menu.icons.completed`     | `{material: LIME_STAINED_GLASS_PANE, name: "{rank}", lore:…` |                                                                                                                    |
| `menu.icons.current`       | `{material: YELLOW_STAINED_GLASS_PANE, name: "{rank}", lor…` |                                                                                                                    |
| `menu.icons.next`          | `{material: ORANGE_STAINED_GLASS_PANE, name: "{rank}", lor…` |                                                                                                                    |
| `menu.icons.locked`        | `{material: RED_STAINED_GLASS_PANE, name: "{rank}", lore: …` |                                                                                                                    |
| `ranks`                    | `(section)`                                                  |                                                                                                                    |
| `ranks.a`                  | `(section)`                                                  |                                                                                                                    |
| `ranks.a.display`          | `"<dark_gray>[<muted>A<dark_gray>]"`                         |                                                                                                                    |
| `ranks.a.cost`             | `0`                                                          |                                                                                                                    |
| `ranks.b`                  | `(section)`                                                  |                                                                                                                    |
| `ranks.b.display`          | `"<dark_gray>[<muted>B<dark_gray>]"`                         |                                                                                                                    |
| `ranks.b.cost`             | `2500`                                                       |                                                                                                                    |
| `ranks.b.commands`         | `[]`                                                         |                                                                                                                    |
| `ranks.c`                  | `(section)`                                                  |                                                                                                                    |
| `ranks.c.display`          | `"<dark_gray>[<white>C<dark_gray>]"`                         |                                                                                                                    |
| `ranks.c.cost`             | `3875`                                                       |                                                                                                                    |
| `ranks.c.commands`         | `[]`                                                         |                                                                                                                    |
| `ranks.…`                  | `(section)`                                                  | 23 more entries in the same shape: d, e, f, g, h, i, j, k, l, m, n, o, p, q, r, s, t, u, v, w, x, y, z             |



## Configuration: `prestiges.yml`

Keys from the default `prestiges.yml`, with the comment written above each key. See [Default files](File-prestiges-yml.md) for the full file.



| Key                        | Default                                                      | What it does                                                                                    |
|----------------------------|--------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| `enabled`                  | `true`                                                       | Infinite, formula based prestiges.                                                              |
| `max-prestige`             | `100000`                                                     |                                                                                                 |
| `require-max-rank`         | `true`                                                       | Reaching the last rank is needed once before prestiging.                                        |
| `reset-rank`               | `false`                                                      | Reset the rank to the first one on every prestige (turn on for "rank A-Z again" style servers). |
| `reset-currencies`         | `[]`                                                         | Currencies set to 0 on prestige.                                                                |
| `currency`                 | `money`                                                      |                                                                                                 |
| `cost`                     | `"100000000 * pow(1.08, prestige)"`                          | Cost to go from {prestige} to the next one. Variables: prestige                                 |
| `confirm`                  | `false`                                                      | Ask for confirmation before /prestige.                                                          |
| `max-prestige-per-command` | `10000`                                                      | Most prestiges done by one /maxprestige.                                                        |
| `display`                  | `"{color}✦{prestige}"`                                       | {prestige} = number, {color} = colour of the highest tier reached below.                        |
| `display-tiers`            | `(section)`                                                  |                                                                                                 |
| `display-tiers.0`          | `"<muted>"`                                                  |                                                                                                 |
| `display-tiers.10`         | `"<highlight>"`                                              |                                                                                                 |
| `display-tiers.50`         | `"<gold>"`                                                   |                                                                                                 |
| `display-tiers.100`        | `"<error>"`                                                  |                                                                                                 |
| `display-tiers.250`        | `"<light_purple>"`                                           |                                                                                                 |
| `display-tiers.500`        | `"<aqua>"`                                                   |                                                                                                 |
| `display-tiers.1000`       | `"<brand>"`                                                  |                                                                                                 |
| `broadcast-every`          | `25`                                                         |                                                                                                 |
| `sound`                    | `"ui.toast.challenge_complete 1 1"`                          |                                                                                                 |
| `rewards`                  | `(section)`                                                  |                                                                                                 |
| `rewards.every`            | `(section)`                                                  | Commands every N prestiges. {player} {prestige}                                                 |
| `rewards.every.10`         | `["tokens give {player} 25000"]`                             |                                                                                                 |
| `rewards.every.50`         | `["gems give {player} 500"]`                                 |                                                                                                 |
| `rewards.at`               | `(section)`                                                  | Commands at an exact prestige.                                                                  |
| `rewards.at.100`           | `["[broadcast]<gold><bold>{player}</bold> reached prestige…` |                                                                                                 |



## Configuration: `rebirths.yml`

Keys from the default `rebirths.yml`, with the comment written above each key. See [Default files](File-rebirths-yml.md) for the full file.



| Key                       | Default                                                    | What it does                                                                        |
|---------------------------|------------------------------------------------------------|-------------------------------------------------------------------------------------|
| `enabled`                 | `true`                                                     | Rebirths: big resets with permanent rewards (see rebirth-bonus in multipliers.yml). |
| `confirm`                 | `true`                                                     |                                                                                     |
| `none-display`            | `"<muted>none"`                                            |                                                                                     |
| `sound`                   | `"entity.ender_dragon.growl 0.6 1.2"`                      |                                                                                     |
| `rebirths`                | `(section)`                                                |                                                                                     |
| `rebirths.1`              | `(section)`                                                |                                                                                     |
| `rebirths.1.display`      | `"<light_purple>❀ I"`                                      |                                                                                     |
| `rebirths.1.requirements` | `{prestige: 100}`                                          |                                                                                     |
| `rebirths.1.cost`         | `{money: 0, tokens: 1000000}`                              |                                                                                     |
| `rebirths.1.reset`        | `{rank: true, prestige: true, currencies: [money]}`        |                                                                                     |
| `rebirths.1.commands`     | `["gems give {player} 1000"]`                              |                                                                                     |
| `rebirths.2`              | `(section)`                                                |                                                                                     |
| `rebirths.2.display`      | `"<light_purple>❀ II"`                                     |                                                                                     |
| `rebirths.2.requirements` | `{prestige: 150}`                                          |                                                                                     |
| `rebirths.2.cost`         | `{tokens: 5000000}`                                        |                                                                                     |
| `rebirths.2.reset`        | `{rank: true, prestige: true, currencies: [money]}`        |                                                                                     |
| `rebirths.2.commands`     | `["gems give {player} 2500"]`                              |                                                                                     |
| `rebirths.3`              | `(section)`                                                |                                                                                     |
| `rebirths.3.display`      | `"<light_purple>❀ III"`                                    |                                                                                     |
| `rebirths.3.requirements` | `{prestige: 200}`                                          |                                                                                     |
| `rebirths.3.cost`         | `{tokens: 25000000}`                                       |                                                                                     |
| `rebirths.3.reset`        | `{rank: true, prestige: true, currencies: [money]}`        |                                                                                     |
| `rebirths.3.commands`     | `["gems give {player} 5000"]`                              |                                                                                     |
| `rebirths.4`              | `(section)`                                                |                                                                                     |
| `rebirths.4.display`      | `"<dark_purple>❀ IV"`                                      |                                                                                     |
| `rebirths.4.requirements` | `{prestige: 300}`                                          |                                                                                     |
| `rebirths.4.cost`         | `{tokens: 100000000}`                                      |                                                                                     |
| `rebirths.4.reset`        | `{rank: true, prestige: true, currencies: [money]}`        |                                                                                     |
| `rebirths.4.commands`     | `["gems give {player} 10000"]`                             |                                                                                     |
| `rebirths.5`              | `(section)`                                                |                                                                                     |
| `rebirths.5.display`      | `"<brand>❀ V"`                                             |                                                                                     |
| `rebirths.5.requirements` | `{prestige: 500, rank: z}`                                 |                                                                                     |
| `rebirths.5.cost`         | `{tokens: 500000000, gems: 50000}`                         |                                                                                     |
| `rebirths.5.reset`        | `{rank: true, prestige: true, currencies: [money]}`        |                                                                                     |
| `rebirths.5.commands`     | `["[broadcast]<gold>{player} reached the final rebirth!"]` |                                                                                     |

---

| [← Previous: Public mines](Public-mines.md) | Page 13 of 120 · Modules | [Next: Pickaxe and skins →](Pickaxe-and-skins.md) |
|:---|:---:|---:|
