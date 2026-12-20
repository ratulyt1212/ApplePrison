| [← Previous: Leaderboards](Leaderboards.md) | Page 46 of 120 · Modules | [Next: Tournaments →](Tournaments.md) |
|:---|:---:|---:|

Configurable custom voucher system backed by vouchers.yml and gg.appleprison.core.item.Vouchers UUID anti-dupe database tracking.

Module id `vouchers` in `config.yml` · config `vouchers.yml`

## Commands



| Command                                        | Aliases   | Permission                   | Notes                                     |
|------------------------------------------------|-----------|------------------------------|-------------------------------------------|
| `/voucher`                                     | /vouchers | `appleprison.admin.vouchers` | Main command (commands.yml key `voucher`) |
| `/voucher list`                                |           | `appleprison.admin.vouchers` |                                           |
| `/voucher reload`                              |           | `appleprison.admin.vouchers` |                                           |
| `/voucher give <player\|@online> <id> [amount]` |           | `appleprison.admin.vouchers` |                                           |
| `/voucher giveall <id> [amount]`               |           | `appleprison.admin.vouchers` |                                           |



## Configuration: `vouchers.yml`

Keys from the default `vouchers.yml`, with the comment written above each key. See [Default files](File-vouchers-yml.md) for the full file.



| Key                                         | Default                                                        | What it does |
|---------------------------------------------|----------------------------------------------------------------|--------------|
| `vouchers`                                  | `(section)`                                                    |              |
| `vouchers.tokens_small`                     | `(section)`                                                    |              |
| `vouchers.tokens_small.display-name`        | `"&#FFD000&lSmall Token Voucher &8(&f10,000&8)"`               |              |
| `vouchers.tokens_small.material`            | `PAPER`                                                        |              |
| `vouchers.tokens_small.glow`                | `true`                                                         |              |
| `vouchers.tokens_small.custom-model-data`   | `0`                                                            |              |
| `vouchers.tokens_small.lore`                | `(section)`                                                    |              |
| `vouchers.tokens_small.bulk`                | `true`                                                         |              |
| `vouchers.tokens_small.permission`          | `""`                                                           |              |
| `vouchers.tokens_small.sound`               | `"entity.player.levelup 0.8 1.4"`                              |              |
| `vouchers.tokens_small.particle`            | `"FIREWORK"`                                                   |              |
| `vouchers.tokens_small.message`             | `"<prefix>&#80FF00Redeemed &#FFD00010,000 Tokens &7voucher!"`  |              |
| `vouchers.tokens_small.broadcast`           | `""`                                                           |              |
| `vouchers.tokens_small.actions`             | `(section)`                                                    |              |
| `vouchers.tokens_mega`                      | `(section)`                                                    |              |
| `vouchers.tokens_mega.display-name`         | `"&#FF8A00&lMega Token Voucher &8(&f250,000&8)"`               |              |
| `vouchers.tokens_mega.material`             | `PAPER`                                                        |              |
| `vouchers.tokens_mega.glow`                 | `true`                                                         |              |
| `vouchers.tokens_mega.custom-model-data`    | `0`                                                            |              |
| `vouchers.tokens_mega.lore`                 | `(section)`                                                    |              |
| `vouchers.tokens_mega.bulk`                 | `true`                                                         |              |
| `vouchers.tokens_mega.permission`           | `""`                                                           |              |
| `vouchers.tokens_mega.sound`                | `"ui.toast.challenge_complete 0.8 1.2"`                        |              |
| `vouchers.tokens_mega.particle`             | `"END_ROD"`                                                    |              |
| `vouchers.tokens_mega.message`              | `"<prefix>&#80FF00Redeemed &#FFD000250,000 Tokens &7voucher!"` |              |
| `vouchers.tokens_mega.broadcast`            | `""`                                                           |              |
| `vouchers.tokens_mega.actions`              | `(section)`                                                    |              |
| `vouchers.gems_pouch`                       | `(section)`                                                    |              |
| `vouchers.gems_pouch.display-name`          | `"&#5DDCFF&lGem Pouch Voucher &8(&f1,000 Gems&8)"`             |              |
| `vouchers.gems_pouch.material`              | `AMETHYST_SHARD`                                               |              |
| `vouchers.gems_pouch.glow`                  | `true`                                                         |              |
| `vouchers.gems_pouch.custom-model-data`     | `0`                                                            |              |
| `vouchers.gems_pouch.lore`                  | `(section)`                                                    |              |
| `vouchers.gems_pouch.bulk`                  | `true`                                                         |              |
| `vouchers.gems_pouch.permission`            | `""`                                                           |              |
| `vouchers.gems_pouch.sound`                 | `"block.amethyst_cluster.break 0.9 1.3"`                       |              |
| `vouchers.gems_pouch.particle`              | `"ENCHANT"`                                                    |              |
| `vouchers.gems_pouch.message`               | `"<prefix>&#80FF00Redeemed &#5DDCFF1,000 Gems &7voucher!"`     |              |
| `vouchers.gems_pouch.broadcast`             | `""`                                                           |              |
| `vouchers.gems_pouch.actions`               | `(section)`                                                    |              |
| `vouchers.money_bundle`                     | `(section)`                                                    |              |
| `vouchers.money_bundle.display-name`        | `"&#80FF00&lMoney Bundle Voucher &8(&f$100,000&8)"`            |              |
| `vouchers.money_bundle.material`            | `EMERALD`                                                      |              |
| `vouchers.money_bundle.glow`                | `true`                                                         |              |
| `vouchers.money_bundle.custom-model-data`   | `0`                                                            |              |
| `vouchers.money_bundle.lore`                | `(section)`                                                    |              |
| `vouchers.money_bundle.bulk`                | `true`                                                         |              |
| `vouchers.money_bundle.permission`          | `""`                                                           |              |
| `vouchers.money_bundle.sound`               | `"entity.experience_orb.pickup 0.9 1.2"`                       |              |
| `vouchers.money_bundle.particle`            | `"HAPPY_VILLAGER"`                                             |              |
| `vouchers.money_bundle.message`             | `"<prefix>&#80FF00Redeemed &#80FF00$100,000 &7voucher!"`       |              |
| `vouchers.money_bundle.broadcast`           | `""`                                                           |              |
| `vouchers.money_bundle.actions`             | `(section)`                                                    |              |
| `vouchers.booster_tokens`                   | `(section)`                                                    |              |
| `vouchers.booster_tokens.display-name`      | `"&#C77DFF&l2x Token Booster &8(&f15m&8)"`                     |              |
| `vouchers.booster_tokens.material`          | `EXPERIENCE_BOTTLE`                                            |              |
| `vouchers.booster_tokens.glow`              | `true`                                                         |              |
| `vouchers.booster_tokens.custom-model-data` | `0`                                                            |              |
| `vouchers.booster_tokens.lore`              | `(section)`                                                    |              |
| `vouchers.booster_tokens.bulk`              | `false`                                                        |              |
| `vouchers.booster_tokens.permission`        | `""`                                                           |              |
| `vouchers.booster_tokens.sound`             | `"block.beacon.activate 0.8 1.5"`                              |              |
| `vouchers.booster_tokens.particle`          | `"WITCH"`                                                      |              |
| `vouchers.booster_tokens.message`           | `"<prefix>&#80FF00Activated &#C77DFF2.0x Token Booster (15…`   |              |
| `vouchers.booster_tokens.broadcast`         | `""`                                                           |              |
| `vouchers.booster_tokens.actions`           | `(section)`                                                    |              |
| `vouchers.example_rank`                     | `(section)`                                                    |              |
| `vouchers.example_rank.display-name`        | `"&#FF4D6D&lExample Rank Voucher"`                             |              |
| `vouchers.example_rank.material`            | `NETHER_STAR`                                                  |              |
| `vouchers.example_rank.glow`                | `true`                                                         |              |
| `vouchers.example_rank.custom-model-data`   | `0`                                                            |              |
| `vouchers.example_rank.lore`                | `(section)`                                                    |              |
| `vouchers.example_rank.bulk`                | `false`                                                        |              |
| `vouchers.example_rank.permission`          | `""`                                                           |              |
| `vouchers.example_rank.sound`               | `"ui.toast.challenge_complete 0.9 1.1"`                        |              |
| `vouchers.example_rank.particle`            | `"TOTEM_OF_UNDYING"`                                           |              |
| `vouchers.example_rank.message`             | `"<prefix>&#80FF00Redeemed &f{name}&#80FF00!"`                 |              |
| `vouchers.example_rank.broadcast`           | `"<prefix>&f{player} &#80FF00redeemed {name}&#80FF00!"`        |              |
| `vouchers.example_rank.actions`             | `(section)`                                                    |              |

---

| [← Previous: Leaderboards](Leaderboards.md) | Page 46 of 120 · Modules | [Next: Tournaments →](Tournaments.md) |
|:---|:---:|---:|
