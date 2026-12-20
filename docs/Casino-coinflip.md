| [← Previous: Daily rewards](Daily-rewards.md) | Page 31 of 120 · Modules | [Next: Raffle →](Raffle.md) |
|:---|:---:|---:|

Casino: player-vs-player coinflips (provably fair, escrowed, animated roll, refunded after crash/quit) and a house double-or-nothing game. Payouts are exact transfers - multipliers never touch gambling money.

Module id `casino` in `config.yml` · config `casino.yml`

- Provably fair: `/coinflip seed`, `/coinflip fair`, `/coinflip verify <id>`.
- Self-exclusion for responsible gambling (`/coinflip excludeself`).

## Commands



| Command                                   | Aliases | Permission                 | Notes                                      |
|-------------------------------------------|---------|----------------------------|--------------------------------------------|
| `/coinflip`                               | /cf     | \-                         | Main command (commands.yml key `coinflip`) |
| `/coinflip create <currency> <amount>`    |         | `appleprison.casino`       | players only                               |
| `/coinflip cancel`                        |         | `appleprison.casino`       | players only                               |
| `/coinflip join <player>`                 |         | `appleprison.casino`       | players only                               |
| `/coinflip seed [seed]`                   |         | `appleprison.casino`       | players only                               |
| `/coinflip fair`                          |         | `appleprison.casino`       | players only                               |
| `/coinflip verify <id>`                   |         | `appleprison.casino`       |                                            |
| `/coinflip stats [player]`                |         | `appleprison.casino`       |                                            |
| `/coinflip top <currency>`                |         | `appleprison.casino`       |                                            |
| `/coinflip excludeself <currency> <days>` |         | `appleprison.casino`       | players only                               |
| `/coinflip excludeselfpermanent`          |         | `appleprison.casino`       | players only                               |
| `/coinflip exclude <currency\|all> [days]` |         | `appleprison.casino`       | players only                               |
| `/coinflip unexclude <player>`            |         | `appleprison.admin.casino` |                                            |
| `/coinflip reload`                        |         | `appleprison.admin.casino` |                                            |
| `/casino`                                 | /gamble | \-                         | Main command (commands.yml key `casino`)   |
| `/casino reload`                          |         | `appleprison.admin.casino` |                                            |



## Configuration: `casino.yml`

Keys from the default `casino.yml`, with the comment written above each key. See [Default files](File-casino-yml.md) for the full file.



| Key                            | Default                  | What it does                                                                        |
|--------------------------------|--------------------------|-------------------------------------------------------------------------------------|
| `currencies`                   | `[money, tokens, gems]`  | Gambling. Payouts are exact transfers: multipliers never apply to bets or winnings. |
| `coinflip`                     | `(section)`              |                                                                                     |
| `coinflip.min-bet`             | `1000`                   |                                                                                     |
| `coinflip.max-bet`             | `0`                      | 0 = no limit                                                                        |
| `coinflip.tax-percent`         | `5`                      | taken from the pot (money sink)                                                     |
| `coinflip.expire-minutes`      | `60`                     | unanswered flips are refunded                                                       |
| `coinflip.broadcast`           | `true`                   |                                                                                     |
| `coinflip.broadcast-win-above` | `1000000000`             |                                                                                     |
| `coinflip.animation`           | `true`                   |                                                                                     |
| `house`                        | `(section)`              |                                                                                     |
| `house.enabled`                | `true`                   |                                                                                     |
| `house.win-chance`             | `47.5`                   | percent, max 50                                                                     |
| `house.min-bet`                | `100`                    |                                                                                     |
| `house.max-bet`                | `10000000`               |                                                                                     |
| `house.cooldown-seconds`       | `3`                      |                                                                                     |
| `menu`                         | `(section)`              |                                                                                     |
| `menu.title`                   | `"<dark_gray>Coinflips"` |                                                                                     |

---

| [← Previous: Daily rewards](Daily-rewards.md) | Page 31 of 120 · Modules | [Next: Raffle →](Raffle.md) |
|:---|:---:|---:|
