| [← Previous: Milestones](Milestones.md) | Page 50 of 120 · Modules | [Next: Ascension →](Ascension.md) |
|:---|:---:|---:|

Player-to-Player Safe Trading (/trade) & High-Stakes Jackpot Arena (/jackpot), integrated with CasinoModule's Coinflip Arena (/cf). Folia, Paper, Java 1.21.6+ Native Dialog, Chest GUI, and Bedrock/Geyser compatible.

Module id `trade` in `config.yml` · config `trade.yml`

## Commands



| Command                  | Aliases | Permission                | Notes                                     |
|--------------------------|---------|---------------------------|-------------------------------------------|
| `/trade`                 | /trades | `appleprison.trade`       | Main command (commands.yml key `trade`)   |
| `/trade accept`          |         | `appleprison.trade`       | players only                              |
| `/trade deny`            |         | `appleprison.trade`       | players only                              |
| `/trade toggle`          |         | `appleprison.trade`       | players only                              |
| `/trade reload`          |         | `appleprison.admin.trade` |                                           |
| `/jackpot`               | /jp     | `appleprison.jackpot`     | Main command (commands.yml key `jackpot`) |
| `/jackpot join <amount>` |         | `appleprison.jackpot`     | players only                              |
| `/jackpot draw`          |         | `appleprison.admin.trade` |                                           |



## Configuration: `trade.yml`

Keys from the default `trade.yml`, with the comment written above each key. See [Default files](File-trade-yml.md) for the full file.



| Key                             | Default     | What it does                         |
|---------------------------------|-------------|--------------------------------------|
| `trade`                         | `(section)` |                                      |
| `trade.request-timeout-seconds` | `60`        |                                      |
| `trade.countdown-seconds`       | `3`         |                                      |
| `trade.max-distance`            | `0`         | 0 = cross-world / unlimited distance |
| `trade.blacklisted-materials`   | `(section)` |                                      |
| `trade.currencies`              | `(section)` |                                      |
| `trade.currencies.tokens`       | `(section)` |                                      |
| `trade.currencies.gems`         | `(section)` |                                      |
| `trade.currencies.money`        | `(section)` |                                      |
| `jackpot`                       | `(section)` |                                      |
| `jackpot.enabled`               | `true`      |                                      |
| `jackpot.currency`              | `tokens`    |                                      |
| `jackpot.min-bet`               | `1000`      |                                      |
| `jackpot.max-bet`               | `10000000`  |                                      |
| `jackpot.tax-percent`           | `5.0`       |                                      |
| `jackpot.round-seconds`         | `60`        |                                      |
| `jackpot.quick-bets`            | `(section)` |                                      |

---

| [← Previous: Milestones](Milestones.md) | Page 50 of 120 · Modules | [Next: Ascension →](Ascension.md) |
|:---|:---:|---:|
