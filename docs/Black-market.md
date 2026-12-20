| [← Previous: Sockets (crystals and attachments)](Sockets-crystals-and-attachments.md) | Page 35 of 120 · Modules | [Next: Player vaults →](Player-vaults.md) |
|:---|:---:|---:|

A rotating black market: every rotation a few random offers with limited stock appear. Stock and per-player purchases are shared server wide and survive restarts. Optionally only open during certain hours.

Module id `black-market` in `config.yml` · config `blackmarket.yml`

## Commands



| Command               | Aliases | Permission                      | Notes                                         |
|-----------------------|---------|---------------------------------|-----------------------------------------------|
| `/blackmarket`        | /bm     | \-                              | Main command (commands.yml key `blackmarket`) |
| `/blackmarket rotate` |         | `appleprison.admin.blackmarket` |                                               |
| `/blackmarket reload` |         | `appleprison.admin.blackmarket` |                                               |



## Configuration: `blackmarket.yml`

Keys from the default `blackmarket.yml`, with the comment written above each key. See [Default files](File-blackmarket-yml.md) for the full file.



| Key                              | Default                                                      | What it does                                                                             |
|----------------------------------|--------------------------------------------------------------|------------------------------------------------------------------------------------------|
| `rotation-minutes`               | `120`                                                        | Rotating black market with limited stock.                                                |
| `offers-per-rotation`            | `4`                                                          |                                                                                          |
| `open-hours`                     | `[]`                                                         | Optional opening hours (24h, in timezone), e.g. \["18-23", "0-2"\]. Empty = always open. |
| `timezone`                       | `UTC`                                                        |                                                                                          |
| `menu`                           | `(section)`                                                  |                                                                                          |
| `menu.title`                     | `"<dark_gray>Black Market"`                                  |                                                                                          |
| `pool`                           | `(section)`                                                  |                                                                                          |
| `pool.booster-tokens`            | `(section)`                                                  |                                                                                          |
| `pool.booster-tokens.weight`     | `10`                                                         |                                                                                          |
| `pool.booster-tokens.currency`   | `gems`                                                       |                                                                                          |
| `pool.booster-tokens.price`      | `400`                                                        |                                                                                          |
| `pool.booster-tokens.stock`      | `20`                                                         |                                                                                          |
| `pool.booster-tokens.per-player` | `2`                                                          |                                                                                          |
| `pool.booster-tokens.give-item`  | `false`                                                      |                                                                                          |
| `pool.booster-tokens.commands`   | `["multiplier booster {player} tokens 3 15m"]`               |                                                                                          |
| `pool.booster-tokens.item`       | `{material: EXPERIENCE_BOTTLE, model: "appleprison:booster…` |                                                                                          |
| `pool.crystal`                   | `(section)`                                                  |                                                                                          |
| `pool.crystal.weight`            | `6`                                                          |                                                                                          |
| `pool.crystal.currency`          | `gems`                                                       |                                                                                          |
| `pool.crystal.price`             | `1500`                                                       |                                                                                          |
| `pool.crystal.stock`             | `5`                                                          |                                                                                          |
| `pool.crystal.per-player`        | `1`                                                          |                                                                                          |
| `pool.crystal.give-item`         | `false`                                                      |                                                                                          |
| `pool.crystal.commands`          | `["sockets give {player} amethyst"]`                         |                                                                                          |
| `pool.crystal.item`              | `{material: AMETHYST_SHARD, model: "appleprison:crystal_am…` |                                                                                          |
| `pool.apple-bomb`                | `(section)`                                                  |                                                                                          |
| `pool.apple-bomb.weight`         | `8`                                                          |                                                                                          |
| `pool.apple-bomb.currency`       | `tokens`                                                     |                                                                                          |
| `pool.apple-bomb.price`          | `500000`                                                     |                                                                                          |
| `pool.apple-bomb.stock`          | `15`                                                         |                                                                                          |
| `pool.apple-bomb.per-player`     | `3`                                                          |                                                                                          |
| `pool.apple-bomb.give-item`      | `false`                                                      |                                                                                          |
| `pool.apple-bomb.commands`       | `["bomb give {player} apple 1"]`                             |                                                                                          |
| `pool.apple-bomb.item`           | `{material: APPLE, model: "appleprison:apple_bomb", custom…` |                                                                                          |
| `pool.diamond-robot`             | `(section)`                                                  |                                                                                          |
| `pool.diamond-robot.weight`      | `2`                                                          |                                                                                          |
| `pool.diamond-robot.currency`    | `gems`                                                       |                                                                                          |
| `pool.diamond-robot.price`       | `10000`                                                      |                                                                                          |
| `pool.diamond-robot.stock`       | `2`                                                          |                                                                                          |
| `pool.diamond-robot.per-player`  | `1`                                                          |                                                                                          |
| `pool.diamond-robot.give-item`   | `false`                                                      |                                                                                          |
| `pool.diamond-robot.commands`    | `["robots give {player} diamond"]`                           |                                                                                          |
| `pool.diamond-robot.item`        | `{material: DIAMOND_BLOCK, model: "appleprison:robot_diamo…` |                                                                                          |
| `pool.autominer`                 | `(section)`                                                  |                                                                                          |
| `pool.autominer.weight`          | `8`                                                          |                                                                                          |
| `pool.autominer.currency`        | `tokens`                                                     |                                                                                          |
| `pool.autominer.price`           | `300000`                                                     |                                                                                          |
| `pool.autominer.stock`           | `25`                                                         |                                                                                          |
| `pool.autominer.per-player`      | `2`                                                          |                                                                                          |
| `pool.autominer.give-item`       | `false`                                                      |                                                                                          |
| `pool.autominer.commands`        | `["autominer give {player} 2h"]`                             |                                                                                          |
| `pool.autominer.item`            | `{material: CLOCK, model: "appleprison:autominer_voucher",…` |                                                                                          |

---

| [← Previous: Sockets (crystals and attachments)](Sockets-crystals-and-attachments.md) | Page 35 of 120 · Modules | [Next: Player vaults →](Player-vaults.md) |
|:---|:---:|---:|
