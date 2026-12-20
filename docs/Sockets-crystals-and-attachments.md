| [← Previous: World bosses](World-bosses.md) | Page 34 of 120 · Modules | [Next: Black market →](Black-market.md) |
|:---|:---:|---:|

Crystals and attachments: socketable items that give the pickaxe permanent multipliers (any currency, blocks, xp, procs, passxp). Apply them by dropping the item onto the pickaxe in your inventory, or through /sockets (which is also how Bedrock players do it). Pickaxe level decides how many crystal slots it has.

Module id `sockets` in `config.yml` · config `sockets.yml`

- Crystals: ruby, topaz, sapphire, amethyst. Attachments: grip, battery, lens.

## Commands



| Command                                | Aliases                 | Permission                  | Notes                                     |
|----------------------------------------|-------------------------|-----------------------------|-------------------------------------------|
| `/sockets`                             | /crystals, /attachments | \-                          | Main command (commands.yml key `sockets`) |
| `/sockets reload`                      |                         | `appleprison.admin.sockets` |                                           |
| `/sockets give <player> <id> [amount]` |                         | `appleprison.admin.sockets` |                                           |



## Configuration: `sockets.yml`

Keys from the default `sockets.yml`, with the comment written above each key. See [Default files](File-sockets-yml.md) for the full file.



| Key                           | Default                                                      | What it does                                                                                                                                                                               |
|-------------------------------|--------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `crystal-slots`               | `"min(5, 1 + floor(level / 50))"`                            | Crystals and attachments. Drop one onto your pickaxe in your inventory or use /sockets. Bonus targets: any currency, blocks, xp, procs, passxp. Variables for slots: level (pickaxe level) |
| `attachment-slots`            | `"2"`                                                        |                                                                                                                                                                                            |
| `return-on-remove`            | `true`                                                       |                                                                                                                                                                                            |
| `bonus-line`                  | `"<gray>{target}: <green>x{value}"`                          |                                                                                                                                                                                            |
| `crystal-hint`                | `["", "<dark_gray>Drop onto your pickaxe to socket it"]`     |                                                                                                                                                                                            |
| `attachment-hint`             | `["", "<dark_gray>Drop onto your pickaxe to attach it"]`     |                                                                                                                                                                                            |
| `menu`                        | `(section)`                                                  |                                                                                                                                                                                            |
| `menu.title`                  | `"<dark_gray>Crystals & attachments"`                        |                                                                                                                                                                                            |
| `crystals`                    | `(section)`                                                  |                                                                                                                                                                                            |
| `crystals.ruby`               | `(section)`                                                  |                                                                                                                                                                                            |
| `crystals.ruby.display`       | `"<red>Ruby Crystal"`                                        |                                                                                                                                                                                            |
| `crystals.ruby.item`          | `{material: RED_DYE, model: "appleprison:crystal_ruby", cu…` |                                                                                                                                                                                            |
| `crystals.ruby.bonuses`       | `{money: 1.05}`                                              |                                                                                                                                                                                            |
| `crystals.topaz`              | `(section)`                                                  |                                                                                                                                                                                            |
| `crystals.topaz.display`      | `"<yellow>Topaz Crystal"`                                    |                                                                                                                                                                                            |
| `crystals.topaz.item`         | `{material: YELLOW_DYE, model: "appleprison:crystal_topaz"…` |                                                                                                                                                                                            |
| `crystals.topaz.bonuses`      | `{tokens: 1.05}`                                             |                                                                                                                                                                                            |
| `crystals.sapphire`           | `(section)`                                                  |                                                                                                                                                                                            |
| `crystals.sapphire.display`   | `"<aqua>Sapphire Crystal"`                                   |                                                                                                                                                                                            |
| `crystals.sapphire.item`      | `{material: LIGHT_BLUE_DYE, model: "appleprison:crystal_sa…` |                                                                                                                                                                                            |
| `crystals.sapphire.bonuses`   | `{gems: 1.05}`                                               |                                                                                                                                                                                            |
| `crystals.amethyst`           | `(section)`                                                  |                                                                                                                                                                                            |
| `crystals.amethyst.display`   | `"<light_purple>Amethyst Crystal"`                           |                                                                                                                                                                                            |
| `crystals.amethyst.item`      | `{material: AMETHYST_SHARD, model: "appleprison:crystal_am…` |                                                                                                                                                                                            |
| `crystals.amethyst.bonuses`   | `{procs: 1.03}`                                              |                                                                                                                                                                                            |
| `attachments`                 | `(section)`                                                  |                                                                                                                                                                                            |
| `attachments.grip`            | `(section)`                                                  |                                                                                                                                                                                            |
| `attachments.grip.display`    | `"<gray>Rubber Grip"`                                        |                                                                                                                                                                                            |
| `attachments.grip.item`       | `{material: SLIME_BALL, model: "appleprison:attachment_gri…` |                                                                                                                                                                                            |
| `attachments.grip.bonuses`    | `{xp: 1.15}`                                                 |                                                                                                                                                                                            |
| `attachments.battery`         | `(section)`                                                  |                                                                                                                                                                                            |
| `attachments.battery.display` | `"<green>Copper Battery"`                                    |                                                                                                                                                                                            |
| `attachments.battery.item`    | `{material: COPPER_INGOT, model: "appleprison:attachment_b…` |                                                                                                                                                                                            |
| `attachments.battery.bonuses` | `{blocks: 1.1}`                                              |                                                                                                                                                                                            |
| `attachments.lens`            | `(section)`                                                  |                                                                                                                                                                                            |
| `attachments.lens.display`    | `"<gold>Lucky Lens"`                                         |                                                                                                                                                                                            |
| `attachments.lens.item`       | `{material: SPYGLASS, model: "appleprison:attachment_lens"…` |                                                                                                                                                                                            |
| `attachments.lens.bonuses`    | `{passxp: 1.2}`                                              |                                                                                                                                                                                            |
| `sounds`                      | `(section)`                                                  |                                                                                                                                                                                            |
| `sounds.apply`                | `BLOCK_AMETHYST_BLOCK_PLACE`                                 |                                                                                                                                                                                            |
| `sounds.remove`               | `BLOCK_AMETHYST_BLOCK_BREAK`                                 |                                                                                                                                                                                            |
| `sounds.error`                | `ENTITY_VILLAGER_NO`                                         |                                                                                                                                                                                            |

---

| [← Previous: World bosses](World-bosses.md) | Page 34 of 120 · Modules | [Next: Black market →](Black-market.md) |
|:---|:---:|---:|
