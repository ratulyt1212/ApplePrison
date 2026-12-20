| [← Previous: Casino (coinflip)](Casino-coinflip.md) | Page 32 of 120 · Modules | [Next: World bosses →](World-bosses.md) |
|:---|:---:|---:|

Timed raffles: players buy tickets into a pool, one ticket wins a share of it when the timer ends and the rest is removed from the economy. Round changes are synchronized: on Folia players buy from different threads. The round is saved after every purchase, so a restart never loses tickets or money.

Module id `raffle` in `config.yml` · config `raffle.yml`

## Commands



| Command                 | Aliases  | Permission                 | Notes                                    |
|-------------------------|----------|----------------------------|------------------------------------------|
| `/raffle`               | /lottery | \-                         | Main command (commands.yml key `raffle`) |
| `/raffle buy <amount>`  |          | \-                         | players only                             |
| `/raffle start`         |          | `appleprison.admin.raffle` |                                          |
| `/raffle draw`          |          | `appleprison.admin.raffle` |                                          |
| `/raffle cancel`        |          | `appleprison.admin.raffle` |                                          |
| `/raffle extend <time>` |          | `appleprison.admin.raffle` |                                          |
| `/raffle reload`        |          | `appleprison.admin.raffle` |                                          |



## Configuration: `raffle.yml`

Keys from the default `raffle.yml`, with the comment written above each key. See [Default files](File-raffle-yml.md) for the full file.



| Key                       | Default               | What it does                                                                                 |
|---------------------------|-----------------------|----------------------------------------------------------------------------------------------|
| `auto-start`              | `true`                | Timed raffle. The winner gets winner-share-percent of the pool; the rest leaves the economy. |
| `currency`                | `tokens`              |                                                                                              |
| `ticket-price`            | `5000`                |                                                                                              |
| `round-minutes`           | `30`                  |                                                                                              |
| `pause-minutes`           | `5`                   |                                                                                              |
| `winner-share-percent`    | `70`                  |                                                                                              |
| `limits`                  | `(section)`           |                                                                                              |
| `limits.per-player`       | `100`                 |                                                                                              |
| `limits.capacity`         | `10000`               |                                                                                              |
| `limits.count-alts-by-ip` | `true`                | accounts from the same IP share the per-player limit (bypass: appleprison.raffle.bypass)     |
| `menu`                    | `(section)`           |                                                                                              |
| `menu.title`              | `"<dark_gray>Raffle"` |                                                                                              |

---

| [← Previous: Casino (coinflip)](Casino-coinflip.md) | Page 32 of 120 · Modules | [Next: World bosses →](World-bosses.md) |
|:---|:---:|---:|
