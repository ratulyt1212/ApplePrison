| [← Previous: Trade and jackpot](Trade-and-jackpot.md) | Page 51 of 120 · Modules | [Next: Player hub menu →](Player-hub-menu.md) |
|:---|:---:|---:|

Rebirth Ascension Perks & Artifacts (/ascension). Permanent meta-progression unlocked on Rebirth: extra Robot slots, stronger Pet bonuses, permanent Sell/Token/Gem/Proc multipliers, Auto-Rankup / Auto-Prestige unlocks, and custom YML perks/artifacts.

Module id `ascension` in `config.yml` · config `ascension.yml`

- Perk effects: MULTIPLIER, ROBOT_SLOTS, PET_BONUS, AUTO_RANKUP, AUTO_PRESTIGE, COMMAND.

## Commands



| Command                                 | Aliases                     | Permission                    | Notes                                       |
|-----------------------------------------|-----------------------------|-------------------------------|---------------------------------------------|
| `/ascension`                            | /ascend, /perks, /artifacts | `appleprison.ascension`       | Main command (commands.yml key `ascension`) |
| `/ascension give <player> <id> [level]` |                             | `appleprison.admin.ascension` |                                             |
| `/ascension reset <player>`             |                             | `appleprison.admin.ascension` |                                             |
| `/ascension reload`                     |                             | `appleprison.admin.ascension` |                                             |



## Configuration: `ascension.yml`

Keys from the default `ascension.yml`, with the comment written above each key. See [Default files](File-ascension-yml.md) for the full file.



| Key                                        | Default                                                        | What it does |
|--------------------------------------------|----------------------------------------------------------------|--------------|
| `perks`                                    | `(section)`                                                    |              |
| `perks.token-mastery`                      | `(section)`                                                    |              |
| `perks.token-mastery.display`              | `"&#FFD000Token Mastery"`                                      |              |
| `perks.token-mastery.description`          | `"+10% permanent Token multiplier per level."`                 |              |
| `perks.token-mastery.icon`                 | `SUNFLOWER`                                                    |              |
| `perks.token-mastery.effect`               | `MULTIPLIER`                                                   |              |
| `perks.token-mastery.target`               | `tokens`                                                       |              |
| `perks.token-mastery.per-level`            | `0.10`                                                         |              |
| `perks.token-mastery.max-level`            | `10`                                                           |              |
| `perks.token-mastery.min-rebirth`          | `1`                                                            |              |
| `perks.token-mastery.currency`             | `gems`                                                         |              |
| `perks.token-mastery.base-cost`            | `500`                                                          |              |
| `perks.token-mastery.cost-scale`           | `1.6`                                                          |              |
| `perks.sell-fortune`                       | `(section)`                                                    |              |
| `perks.sell-fortune.display`               | `"&#80FF00Sell Fortune"`                                       |              |
| `perks.sell-fortune.description`           | `"+12% permanent Sell / Money multiplier per level."`          |              |
| `perks.sell-fortune.icon`                  | `GOLD_INGOT`                                                   |              |
| `perks.sell-fortune.effect`                | `MULTIPLIER`                                                   |              |
| `perks.sell-fortune.target`                | `money`                                                        |              |
| `perks.sell-fortune.per-level`             | `0.12`                                                         |              |
| `perks.sell-fortune.max-level`             | `10`                                                           |              |
| `perks.sell-fortune.min-rebirth`           | `1`                                                            |              |
| `perks.sell-fortune.currency`              | `gems`                                                         |              |
| `perks.sell-fortune.base-cost`             | `500`                                                          |              |
| `perks.sell-fortune.cost-scale`            | `1.6`                                                          |              |
| `perks.robot-architect`                    | `(section)`                                                    |              |
| `perks.robot-architect.display`            | `"&#00E5FFRobot Architect"`                                    |              |
| `perks.robot-architect.description`        | `"+1 permanent Robot slot per level."`                         |              |
| `perks.robot-architect.icon`               | `IRON_BLOCK`                                                   |              |
| `perks.robot-architect.effect`             | `ROBOT_SLOTS`                                                  |              |
| `perks.robot-architect.per-level`          | `1`                                                            |              |
| `perks.robot-architect.max-level`          | `5`                                                            |              |
| `perks.robot-architect.min-rebirth`        | `1`                                                            |              |
| `perks.robot-architect.currency`           | `gems`                                                         |              |
| `perks.robot-architect.base-cost`          | `1500`                                                         |              |
| `perks.robot-architect.cost-scale`         | `2.0`                                                          |              |
| `perks.pet-whisperer`                      | `(section)`                                                    |              |
| `perks.pet-whisperer.display`              | `"&#FF8A00Pet Whisperer"`                                      |              |
| `perks.pet-whisperer.description`          | `"+15% stronger active Pet bonuses per level."`                |              |
| `perks.pet-whisperer.icon`                 | `BONE`                                                         |              |
| `perks.pet-whisperer.effect`               | `PET_BONUS`                                                    |              |
| `perks.pet-whisperer.per-level`            | `0.15`                                                         |              |
| `perks.pet-whisperer.max-level`            | `5`                                                            |              |
| `perks.pet-whisperer.min-rebirth`          | `2`                                                            |              |
| `perks.pet-whisperer.currency`             | `gems`                                                         |              |
| `perks.pet-whisperer.base-cost`            | `1200`                                                         |              |
| `perks.pet-whisperer.cost-scale`           | `1.8`                                                          |              |
| `perks.enchant-overclock`                  | `(section)`                                                    |              |
| `perks.enchant-overclock.display`          | `"&#B36BFFEnchant Overclock"`                                  |              |
| `perks.enchant-overclock.description`      | `"+5% permanent Enchant proc chance per level."`               |              |
| `perks.enchant-overclock.icon`             | `ENCHANTED_BOOK`                                               |              |
| `perks.enchant-overclock.effect`           | `MULTIPLIER`                                                   |              |
| `perks.enchant-overclock.target`           | `procs`                                                        |              |
| `perks.enchant-overclock.per-level`        | `0.05`                                                         |              |
| `perks.enchant-overclock.max-level`        | `5`                                                            |              |
| `perks.enchant-overclock.min-rebirth`      | `2`                                                            |              |
| `perks.enchant-overclock.currency`         | `gems`                                                         |              |
| `perks.enchant-overclock.base-cost`        | `2000`                                                         |              |
| `perks.enchant-overclock.cost-scale`       | `2.0`                                                          |              |
| `artifacts`                                | `(section)`                                                    |              |
| `artifacts.auto-rankup-core`               | `(section)`                                                    |              |
| `artifacts.auto-rankup-core.display`       | `"&#80FF00Auto-Rankup Core"`                                   |              |
| `artifacts.auto-rankup-core.description`   | `"Permanently unlocks automatic Rankups."`                     |              |
| `artifacts.auto-rankup-core.icon`          | `REDSTONE_BLOCK`                                               |              |
| `artifacts.auto-rankup-core.effect`        | `AUTO_RANKUP`                                                  |              |
| `artifacts.auto-rankup-core.min-rebirth`   | `1`                                                            |              |
| `artifacts.auto-rankup-core.currency`      | `gems`                                                         |              |
| `artifacts.auto-rankup-core.base-cost`     | `1000`                                                         |              |
| `artifacts.auto-prestige-core`             | `(section)`                                                    |              |
| `artifacts.auto-prestige-core.display`     | `"&#00E5FFAuto-Prestige Core"`                                 |              |
| `artifacts.auto-prestige-core.description` | `"Permanently unlocks automatic Prestiges."`                   |              |
| `artifacts.auto-prestige-core.icon`        | `BEACON`                                                       |              |
| `artifacts.auto-prestige-core.effect`      | `AUTO_PRESTIGE`                                                |              |
| `artifacts.auto-prestige-core.min-rebirth` | `2`                                                            |              |
| `artifacts.auto-prestige-core.currency`    | `gems`                                                         |              |
| `artifacts.auto-prestige-core.base-cost`   | `2500`                                                         |              |
| `artifacts.crown-of-ascension`             | `(section)`                                                    |              |
| `artifacts.crown-of-ascension.display`     | `"&#FFD000Crown of Ascension"`                                 |              |
| `artifacts.crown-of-ascension.description` | `"Mythic relic granting +25% to ALL multipliers permanently."` |              |
| `artifacts.crown-of-ascension.icon`        | `NETHER_STAR`                                                  |              |
| `artifacts.crown-of-ascension.effect`      | `MULTIPLIER`                                                   |              |
| `artifacts.crown-of-ascension.target`      | `all`                                                          |              |
| `artifacts.crown-of-ascension.per-level`   | `0.25`                                                         |              |
| `artifacts.crown-of-ascension.min-rebirth` | `3`                                                            |              |
| `artifacts.crown-of-ascension.currency`    | `gems`                                                         |              |
| `artifacts.crown-of-ascension.base-cost`   | `10000`                                                        |              |

---

| [← Previous: Trade and jackpot](Trade-and-jackpot.md) | Page 51 of 120 · Modules | [Next: Player hub menu →](Player-hub-menu.md) |
|:---|:---:|---:|
