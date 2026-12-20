| [← Previous: Player settings](Player-settings.md) | Page 45 of 120 · Modules | [Next: Vouchers →](Vouchers.md) |
|:---|:---:|---:|

Cached leaderboards, refreshed asynchronously on an interval. Reading a leaderboard (placeholders, /top, the top menu, holograms) never touches the database.

Module id `leaderboards` in `config.yml` · config `leaderboards.yml`

- Holograms with `/top hologram <board>`.

## Commands



| Command                        | Aliases               | Permission                       | Notes                                 |
|--------------------------------|-----------------------|----------------------------------|---------------------------------------|
| `/top`                         | /leaderboard, /baltop | \-                               | Main command (commands.yml key `top`) |
| `/top reload`                  |                       | `appleprison.admin.leaderboards` |                                       |
| `/top hologram <board\|remove>` |                       | `appleprison.admin.leaderboards` | players only                          |



## Configuration: `leaderboards.yml`

Keys from the default `leaderboards.yml`, with the comment written above each key. See [Default files](File-leaderboards-yml.md) for the full file.



| Key                              | Default                                          | What it does                                                                                                                                                                                                             |
|----------------------------------|--------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `size`                           | `50`                                             | Number of top entries cached per leaderboard (minimum 3).                                                                                                                                                                |
| `refresh-seconds`                | `60`                                             | How often (in seconds) leaderboards are refreshed asynchronously (minimum 30).                                                                                                                                           |
| `hologram`                       | `(section)`                                      | Hologram display formatting (/top hologram \<board\|remove\>)                                                                                                                                                            |
| `hologram.title`                 | `"&#FF8A00ᴛᴏᴘ {board}"`                          |                                                                                                                                                                                                                          |
| `hologram.line`                  | `"&7#{position} &f{player} &8• &#FFD000{value}"` |                                                                                                                                                                                                                          |
| `hologram.empty`                 | `"&7No entries yet."`                            |                                                                                                                                                                                                                          |
| `currency-icon`                  | `SUNFLOWER`                                      | Default icon for currency boards (currency\_\<id\>) when no per-currency override is set.                                                                                                                                |
| `boards`                         | `(section)`                                      | Board definitions: enabled, display name, and icon material. Currency boards are generated automatically as currency\_\<id\> from currencies.yml, and can be overridden here using their board id (e.g. currency_money). |
| `boards.prestige`                | `(section)`                                      |                                                                                                                                                                                                                          |
| `boards.prestige.enabled`        | `true`                                           |                                                                                                                                                                                                                          |
| `boards.prestige.display`        | `"Prestige"`                                     |                                                                                                                                                                                                                          |
| `boards.prestige.icon`           | `NETHER_STAR`                                    |                                                                                                                                                                                                                          |
| `boards.rebirth`                 | `(section)`                                      |                                                                                                                                                                                                                          |
| `boards.rebirth.enabled`         | `true`                                           |                                                                                                                                                                                                                          |
| `boards.rebirth.display`         | `"Rebirths"`                                     |                                                                                                                                                                                                                          |
| `boards.rebirth.icon`            | `TOTEM_OF_UNDYING`                               |                                                                                                                                                                                                                          |
| `boards.rank`                    | `(section)`                                      |                                                                                                                                                                                                                          |
| `boards.rank.enabled`            | `true`                                           |                                                                                                                                                                                                                          |
| `boards.rank.display`            | `"Rank"`                                         |                                                                                                                                                                                                                          |
| `boards.rank.icon`               | `LADDER`                                         |                                                                                                                                                                                                                          |
| `boards.blocks`                  | `(section)`                                      |                                                                                                                                                                                                                          |
| `boards.blocks.enabled`          | `true`                                           |                                                                                                                                                                                                                          |
| `boards.blocks.display`          | `"Blocks Mined"`                                 |                                                                                                                                                                                                                          |
| `boards.blocks.icon`             | `DIAMOND_PICKAXE`                                |                                                                                                                                                                                                                          |
| `boards.gang`                    | `(section)`                                      |                                                                                                                                                                                                                          |
| `boards.gang.enabled`            | `true`                                           |                                                                                                                                                                                                                          |
| `boards.gang.display`            | `"Gangs"`                                        |                                                                                                                                                                                                                          |
| `boards.gang.icon`               | `WHITE_BANNER`                                   |                                                                                                                                                                                                                          |
| `boards.currency_money`          | `(section)`                                      |                                                                                                                                                                                                                          |
| `boards.currency_money.enabled`  | `true`                                           |                                                                                                                                                                                                                          |
| `boards.currency_money.display`  | `"Money"`                                        |                                                                                                                                                                                                                          |
| `boards.currency_money.icon`     | `EMERALD`                                        |                                                                                                                                                                                                                          |
| `boards.currency_tokens`         | `(section)`                                      |                                                                                                                                                                                                                          |
| `boards.currency_tokens.enabled` | `true`                                           |                                                                                                                                                                                                                          |
| `boards.currency_tokens.display` | `"Tokens"`                                       |                                                                                                                                                                                                                          |
| `boards.currency_tokens.icon`    | `SUNFLOWER`                                      |                                                                                                                                                                                                                          |
| `boards.currency_gems`           | `(section)`                                      |                                                                                                                                                                                                                          |
| `boards.currency_gems.enabled`   | `true`                                           |                                                                                                                                                                                                                          |
| `boards.currency_gems.display`   | `"Gems"`                                         |                                                                                                                                                                                                                          |
| `boards.currency_gems.icon`      | `DIAMOND`                                        |                                                                                                                                                                                                                          |

---

| [← Previous: Player settings](Player-settings.md) | Page 45 of 120 · Modules | [Next: Vouchers →](Vouchers.md) |
|:---|:---:|---:|
