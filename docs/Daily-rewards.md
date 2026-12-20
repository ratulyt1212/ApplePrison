| [← Previous: Battle pass](Battle-pass.md) | Page 30 of 120 · Modules | [Next: Casino (coinflip) →](Casino-coinflip.md) |
|:---|:---:|---:|

Daily login rewards with a streak. One claim per calendar day; missing a day resets the streak. The reward list repeats after its last day.

Module id `daily-rewards` in `config.yml` · config `daily.yml`

## Commands



| Command  | Aliases           | Permission              | Notes                                   |
|----------|-------------------|-------------------------|-----------------------------------------|
| `/daily` | /reward, /rewards | `appleprison.daily.use` | Main command (commands.yml key `daily`) |



## Configuration: `daily.yml`

Keys from the default `daily.yml`, with the comment written above each key. See [Default files](File-daily-yml.md) for the full file.



| Key              | Default                                                      | What it does                                                                                                          |
|------------------|--------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| `timezone`       | `UTC`                                                        | Daily login rewards. Claim once per day with /daily; missing a day resets the streak. Days repeat after the last one. |
| `menu`           | `(section)`                                                  |                                                                                                                       |
| `menu.title`     | `"<dark_gray>Daily rewards"`                                 |                                                                                                                       |
| `days`           | `(section)`                                                  |                                                                                                                       |
| `days.1`         | `["tokens give {player} 5000"]`                              |                                                                                                                       |
| `days.2`         | `["money give {player} 1000000"]`                            |                                                                                                                       |
| `days.3`         | `["tokens give {player} 15000"]`                             |                                                                                                                       |
| `days.4`         | `["gems give {player} 50"]`                                  |                                                                                                                       |
| `days.5`         | `["bomb give {player} small 2"]`                             |                                                                                                                       |
| `days.6`         | `["autominer voucher {player} 30m"]`                         |                                                                                                                       |
| `days.7`         | `["gems give {player} 250", "multiplier booster {player} t…` |                                                                                                                       |
| `descriptions`   | `(section)`                                                  |                                                                                                                       |
| `descriptions.1` | `["<yellow>5,000 tokens"]`                                   |                                                                                                                       |
| `descriptions.2` | `["<green>$1M"]`                                             |                                                                                                                       |
| `descriptions.3` | `["<yellow>15,000 tokens"]`                                  |                                                                                                                       |
| `descriptions.4` | `["<aqua>50 gems"]`                                          |                                                                                                                       |
| `descriptions.5` | `["<red>2 small bombs"]`                                     |                                                                                                                       |
| `descriptions.6` | `["<gold>30m autominer"]`                                    |                                                                                                                       |
| `descriptions.7` | `["<aqua>250 gems", "<gold>x2 token booster (30m)"]`         |                                                                                                                       |

---

| [← Previous: Battle pass](Battle-pass.md) | Page 30 of 120 · Modules | [Next: Casino (coinflip) →](Casino-coinflip.md) |
|:---|:---:|---:|
