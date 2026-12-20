| [← Previous: Black market](Black-market.md) | Page 36 of 120 · Modules | [Next: Momentum →](Momentum.md) |
|:---|:---:|---:|

Player vaults (/pv, /pv ) with selector Dialog & GUI, custom vault names/icons, and anti-dupe lock until DB writes complete.

Module id `vaults` in `config.yml` · config `vaults.yml`

- Number of vaults by permission `appleprison.vaults.<n>`.

## Commands



| Command                        | Aliases              | Permission                 | Notes                                    |
|--------------------------------|----------------------|----------------------------|------------------------------------------|
| `/pv`                          | /vault, /playervault | \-                         | Main command (commands.yml key `vaults`) |
| `/pv rename <number> <name>`   |                      | \-                         | players only                             |
| `/pv icon <number> <material>` |                      | \-                         | players only                             |
| `/pv reload`                   |                      | `appleprison.admin.vaults` |                                          |



## Configuration: `vaults.yml`

Keys from the default `vaults.yml`, with the comment written above each key. See [Default files](File-vaults-yml.md) for the full file.



| Key                | Default                        | What it does                                                                                                         |
|--------------------|--------------------------------|----------------------------------------------------------------------------------------------------------------------|
| `default-vaults`   | `1`                            | Player vaults (/pv selector, /pv \<number\>). Extra vaults with appleprison.vaults.\<number\> (highest number wins). |
| `max-vaults`       | `27`                           |                                                                                                                      |
| `rows`             | `6`                            |                                                                                                                      |
| `default-icon`     | `CHEST`                        |                                                                                                                      |
| `selectable-icons` | `(section)`                    |                                                                                                                      |
| `sounds`           | `(section)`                    |                                                                                                                      |
| `sounds.open`      | `BLOCK_CHEST_OPEN`             |                                                                                                                      |
| `sounds.close`     | `BLOCK_CHEST_CLOSE`            |                                                                                                                      |
| `sounds.customize` | `ENTITY_EXPERIENCE_ORB_PICKUP` |                                                                                                                      |
| `sounds.error`     | `ENTITY_VILLAGER_NO`           |                                                                                                                      |

---

| [← Previous: Black market](Black-market.md) | Page 36 of 120 · Modules | [Next: Momentum →](Momentum.md) |
|:---|:---:|---:|
