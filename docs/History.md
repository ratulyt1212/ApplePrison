| [← Previous: Multipliers](Multipliers.md) | Page 11 of 120 · Modules | [Next: Public mines →](Public-mines.md) |
|:---|:---:|---:|

Transaction history (payments, notes, admin changes, rankups, prestiges, enchant purchases). Entries are queued in memory and written to the database in batches, so logging never costs main-thread time.

Module id `history` in `config.yml` · config `history.yml`

## Commands



| Command           | Aliases       | Permission                  | Notes                                     |
|-------------------|---------------|-----------------------------|-------------------------------------------|
| `/history`        | /transactions | \-                          | Main command (commands.yml key `history`) |
| `/history reload` |               | `appleprison.admin.history` |                                           |



## Configuration: `history.yml`

Keys from the default `history.yml`, with the comment written above each key. See [Default files](File-history-yml.md) for the full file.



| Key                    | Default          | What it does |
|------------------------|------------------|--------------|
| `retention-days`       | `30`             |              |
| `query-limit`          | `270`            |              |
| `batch-size`           | `5000`           |              |
| `flush-interval-ticks` | `100`            |              |
| `page-size`            | `8`              |              |
| `type-icons`           | `(section)`      |              |
| `type-icons.default`   | `PAPER`          |              |
| `type-icons.currency`  | `GOLD_INGOT`     |              |
| `type-icons.exchange`  | `EMERALD`        |              |
| `type-icons.purchase`  | `DIAMOND`        |              |
| `type-icons.admin`     | `COMMAND_BLOCK`  |              |
| `type-icons.casino`    | `GOLD_NUGGET`    |              |
| `type-icons.raffle`    | `NAME_TAG`       |              |
| `type-icons.dashboard` | `COMPASS`        |              |
| `type-icons.enchant`   | `ENCHANTED_BOOK` |              |

---

| [← Previous: Multipliers](Multipliers.md) | Page 11 of 120 · Modules | [Next: Public mines →](Public-mines.md) |
|:---|:---:|---:|
