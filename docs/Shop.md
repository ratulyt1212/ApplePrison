| [← Previous: Jobs](Jobs.md) | Page 27 of 120 · Modules | [Next: Pets →](Pets.md) |
|:---|:---:|---:|

A configurable shop: categories of items bought with any currency. An entry either hands out an item, runs commands, or both. Payment is taken before anything is given.

Module id `shop` in `config.yml` · config `shop.yml`

## Commands



| Command                                               | Aliases | Permission               | Notes                                  |
|-------------------------------------------------------|---------|--------------------------|----------------------------------------|
| `/shop`                                               | /store  | \-                       | Main command (commands.yml key `shop`) |
| `/shop reload`                                        |         | `appleprison.admin.shop` |                                        |
| `/shop setprice <category> <item> <price> [currency]` |         | `appleprison.admin.shop` |                                        |



## Configuration: `shop.yml`

Keys from the default `shop.yml`, with the comment written above each key. See [Default files](File-shop-yml.md) for the full file.



| Key                            | Default                           | What it does                                                                                                         |
|--------------------------------|-----------------------------------|----------------------------------------------------------------------------------------------------------------------|
| `title`                        | `"&#FF8A00ꜱʜᴏᴘ &8• &fCategories"` | ApplePrison - Shop Configuration (/shop) Every category, item, price, currency, and permission is 100% configurable. |
| `rows`                         | `3`                               |                                                                                                                      |
| `filler`                       | `(section)`                       |                                                                                                                      |
| `filler.material`              | `BLACK_STAINED_GLASS_PANE`        |                                                                                                                      |
| `filler.name`                  | `" "`                             |                                                                                                                      |
| `categories`                   | `(section)`                       |                                                                                                                      |
| `categories.boosters`          | `(section)`                       |                                                                                                                      |
| `categories.boosters.slot`     | `11`                              |                                                                                                                      |
| `categories.boosters.title`    | `"Boosters"`                      |                                                                                                                      |
| `categories.boosters.rows`     | `4`                               |                                                                                                                      |
| `categories.boosters.icon`     | `(section)`                       |                                                                                                                      |
| `categories.boosters.items`    | `(section)`                       |                                                                                                                      |
| `categories.bombs`             | `(section)`                       |                                                                                                                      |
| `categories.bombs.slot`        | `12`                              |                                                                                                                      |
| `categories.bombs.title`       | `"Bombs"`                         |                                                                                                                      |
| `categories.bombs.rows`        | `4`                               |                                                                                                                      |
| `categories.bombs.icon`        | `(section)`                       |                                                                                                                      |
| `categories.bombs.items`       | `(section)`                       |                                                                                                                      |
| `categories.blocks`            | `(section)`                       |                                                                                                                      |
| `categories.blocks.slot`       | `13`                              |                                                                                                                      |
| `categories.blocks.title`      | `"Blocks"`                        |                                                                                                                      |
| `categories.blocks.rows`       | `4`                               |                                                                                                                      |
| `categories.blocks.icon`       | `(section)`                       |                                                                                                                      |
| `categories.blocks.items`      | `(section)`                       |                                                                                                                      |
| `categories.consumables`       | `(section)`                       |                                                                                                                      |
| `categories.consumables.slot`  | `14`                              |                                                                                                                      |
| `categories.consumables.title` | `"Consumables"`                   |                                                                                                                      |
| `categories.consumables.rows`  | `4`                               |                                                                                                                      |
| `categories.consumables.icon`  | `(section)`                       |                                                                                                                      |
| `categories.consumables.items` | `(section)`                       |                                                                                                                      |
| `categories.utility`           | `(section)`                       |                                                                                                                      |
| `categories.utility.slot`      | `15`                              |                                                                                                                      |
| `categories.utility.title`     | `"Utility"`                       |                                                                                                                      |
| `categories.utility.rows`      | `4`                               |                                                                                                                      |
| `categories.utility.icon`      | `(section)`                       |                                                                                                                      |
| `categories.utility.items`     | `(section)`                       |                                                                                                                      |
| `categories.minions`           | `(section)`                       |                                                                                                                      |
| `categories.minions.slot`      | `16`                              |                                                                                                                      |
| `categories.minions.title`     | `"Minions & Fuel"`                |                                                                                                                      |
| `categories.minions.rows`      | `4`                               |                                                                                                                      |
| `categories.minions.icon`      | `(section)`                       |                                                                                                                      |
| `categories.minions.items`     | `(section)`                       |                                                                                                                      |

---

| [← Previous: Jobs](Jobs.md) | Page 27 of 120 · Modules | [Next: Pets →](Pets.md) |
|:---|:---:|---:|
