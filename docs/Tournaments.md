| [← Previous: Vouchers](Vouchers.md) | Page 47 of 120 · Modules | [Next: Powerup orbs →](Powerup-orbs.md) |
|:---|:---:|---:|

Scheduled server-wide mining competitions with custom YML-defined tournaments, interval or real-world timezone (e.g. EST) scheduling, live standings, and top-N rewards.

Module id `tournaments` in `config.yml` · config `tournaments.yml`

- Objectives: BLOCKS_MINED, TOKENS_EARNED, CURRENCY_EARNED, BOSS_DAMAGE, HIGHEST_COMBO. Timing: INTERVAL or SCHEDULE.

## Commands



| Command                             | Aliases                | Permission                      | Notes                                        |
|-------------------------------------|------------------------|---------------------------------|----------------------------------------------|
| `/tournament`                       | /tourney, /tournaments | \-                              | Main command (commands.yml key `tournament`) |
| `/tournament start [id] [duration]` |                        | `appleprison.admin.tournaments` |                                              |
| `/tournament stop`                  |                        | `appleprison.admin.tournaments` |                                              |
| `/tournament reload`                |                        | `appleprison.admin.tournaments` |                                              |



## Configuration: `tournaments.yml`

Keys from the default `tournaments.yml`, with the comment written above each key. See [Default files](File-tournaments-yml.md) for the full file.



| Key                                              | Default                                                      | What it does                                                                                                                        |
|--------------------------------------------------|--------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `menu`                                           | `(section)`                                                  |                                                                                                                                     |
| `menu.use-dialog`                                | `true`                                                       |                                                                                                                                     |
| `scheduler`                                      | `(section)`                                                  |                                                                                                                                     |
| `scheduler.enabled`                              | `true`                                                       |                                                                                                                                     |
| `scheduler.mode`                                 | `INTERVAL`                                                   | Modes: INTERVAL (every interval), SCHEDULE (exact times in timezone), BOTH                                                          |
| `scheduler.interval`                             | `"1h"`                                                       | Interval between tournaments when mode is INTERVAL or BOTH (e.g. "30m", "1h", "2h")                                                 |
| `scheduler.duration`                             | `"30m"`                                                      | Default tournament duration (e.g. "15m", "30m", "1h")                                                                               |
| `scheduler.min-players`                          | `1`                                                          |                                                                                                                                     |
| `scheduler.timezone`                             | `"America/New_York"`                                         | Timezone for SCHEDULE mode (e.g. "America/New_York" for EST/EDT, "UTC", "Europe/London")                                            |
| `scheduler.times`                                | `(section)`                                                  | Exact 24-hour HH:mm times in the timezone above (used when mode is SCHEDULE or BOTH)                                                |
| `announcements`                                  | `(section)`                                                  |                                                                                                                                     |
| `announcements.intervals`                        | `(section)`                                                  | Broadcast remaining time reminders in chat                                                                                          |
| `bossbar`                                        | `(section)`                                                  |                                                                                                                                     |
| `bossbar.enabled`                                | `true`                                                       |                                                                                                                                     |
| `bossbar.color`                                  | `YELLOW`                                                     |                                                                                                                                     |
| `bossbar.style`                                  | `SEGMENTED_10`                                               |                                                                                                                                     |
| `bossbar.title`                                  | `"&#FFD000⚔ {type} Tournament &8• &f{time} &8• &7Rank: &#5…` |                                                                                                                                     |
| `tournaments`                                    | `(section)`                                                  | Define any number of custom tournaments below! Objectives: BLOCKS_MINED, TOKENS_EARNED, CURRENCY_EARNED, BOSS_DAMAGE, HIGHEST_COMBO |
| `tournaments.blocks-mined`                       | `(section)`                                                  |                                                                                                                                     |
| `tournaments.blocks-mined.enabled`               | `true`                                                       |                                                                                                                                     |
| `tournaments.blocks-mined.objective`             | `BLOCKS_MINED`                                               |                                                                                                                                     |
| `tournaments.blocks-mined.display-name`          | `"Blocks Mined"`                                             |                                                                                                                                     |
| `tournaments.blocks-mined.description`           | `"Mine as many blocks as possible before time runs out!"`    |                                                                                                                                     |
| `tournaments.blocks-mined.icon`                  | `DIAMOND_PICKAXE`                                            |                                                                                                                                     |
| `tournaments.blocks-mined.duration`              | `"30m"`                                                      |                                                                                                                                     |
| `tournaments.blocks-mined.rewards`               | `(section)`                                                  | Optional filters for BLOCKS_MINED: mine: "A" materials: \[EMERALD_ORE, EMERALD_BLOCK\]                                              |
| `tournaments.blocks-mined.participation-reward`  | `(section)`                                                  |                                                                                                                                     |
| `tournaments.tokens-earned`                      | `(section)`                                                  |                                                                                                                                     |
| `tournaments.tokens-earned.enabled`              | `true`                                                       |                                                                                                                                     |
| `tournaments.tokens-earned.objective`            | `TOKENS_EARNED`                                              |                                                                                                                                     |
| `tournaments.tokens-earned.currency`             | `tokens`                                                     |                                                                                                                                     |
| `tournaments.tokens-earned.display-name`         | `"Tokens Earned"`                                            |                                                                                                                                     |
| `tournaments.tokens-earned.description`          | `"Earn the most Tokens from mining & enchants!"`             |                                                                                                                                     |
| `tournaments.tokens-earned.icon`                 | `SUNFLOWER`                                                  |                                                                                                                                     |
| `tournaments.tokens-earned.duration`             | `"30m"`                                                      |                                                                                                                                     |
| `tournaments.tokens-earned.rewards`              | `(section)`                                                  |                                                                                                                                     |
| `tournaments.tokens-earned.participation-reward` | `(section)`                                                  |                                                                                                                                     |
| `tournaments.boss-damage`                        | `(section)`                                                  |                                                                                                                                     |
| `tournaments.boss-damage.enabled`                | `true`                                                       |                                                                                                                                     |
| `tournaments.boss-damage.objective`              | `BOSS_DAMAGE`                                                |                                                                                                                                     |
| `tournaments.boss-damage.display-name`           | `"Boss Damage"`                                              |                                                                                                                                     |
| `tournaments.boss-damage.description`            | `"Deal the highest total damage to Prison Bosses!"`          |                                                                                                                                     |
| `tournaments.boss-damage.icon`                   | `NETHERITE_SWORD`                                            |                                                                                                                                     |
| `tournaments.boss-damage.duration`               | `"30m"`                                                      |                                                                                                                                     |
| `tournaments.boss-damage.rewards`                | `(section)`                                                  |                                                                                                                                     |
| `tournaments.boss-damage.participation-reward`   | `(section)`                                                  |                                                                                                                                     |
| `tournaments.highest-combo`                      | `(section)`                                                  |                                                                                                                                     |
| `tournaments.highest-combo.enabled`              | `true`                                                       |                                                                                                                                     |
| `tournaments.highest-combo.objective`            | `HIGHEST_COMBO`                                              |                                                                                                                                     |
| `tournaments.highest-combo.display-name`         | `"Highest Combo"`                                            |                                                                                                                                     |
| `tournaments.highest-combo.description`          | `"Reach the highest mining momentum combo!"`                 |                                                                                                                                     |
| `tournaments.highest-combo.icon`                 | `BLAZE_POWDER`                                               |                                                                                                                                     |
| `tournaments.highest-combo.duration`             | `"15m"`                                                      |                                                                                                                                     |
| `tournaments.highest-combo.rewards`              | `(section)`                                                  |                                                                                                                                     |
| `tournaments.highest-combo.participation-reward` | `(section)`                                                  |                                                                                                                                     |

---

| [← Previous: Vouchers](Vouchers.md) | Page 47 of 120 · Modules | [Next: Powerup orbs →](Powerup-orbs.md) |
|:---|:---:|---:|
