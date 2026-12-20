| [← Previous: AntiCheat and staff](AntiCheat-and-staff.md) | Page 18 of 120 · Modules | [Next: Bombs →](Bombs.md) |
|:---|:---:|---:|

AFK autominer: while a player with autominer time stands in an autominer region, their best prison pickaxe "mines" virtually every interval. Earnings use the reward mine's average block price, fortune, multipliers and the expected activations of autominer-compatible enchants. No blocks are touched, so it costs nothing.

Module id `autominer` in `config.yml` · config `autominer.yml`

## Commands



| Command                                       | Aliases | Permission                    | Notes                                       |
|-----------------------------------------------|---------|-------------------------------|---------------------------------------------|
| `/autominer`                                  | /am     | \-                            | Main command (commands.yml key `autominer`) |
| `/autominer toggle`                           |         | \-                            | players only                                |
| `/autominer status`                           |         | \-                            | players only                                |
| `/autominer regions`                          |         | `appleprison.admin.autominer` |                                             |
| `/autominer reload`                           |         | `appleprison.admin.autominer` |                                             |
| `/autominer give <player> <time>`             |         | `appleprison.admin.autominer` |                                             |
| `/autominer resetstats <player>`              |         | `appleprison.admin.autominer` |                                             |
| `/autominer voucher <player> <time> [amount]` |         | `appleprison.admin.autominer` |                                             |
| `/autominer setregion <name>`                 |         | `appleprison.admin.autominer` | players only                                |
| `/autominer setteleport`                      |         | `appleprison.admin.autominer` | players only                                |
| `/autominer delregion <name>`                 |         | `appleprison.admin.autominer` |                                             |



## Configuration: `autominer.yml`

Keys from the default `autominer.yml`, with the comment written above each key. See [Default files](File-autominer-yml.md) for the full file.



| Key                              | Default                                                      | What it does                                                                                                                                                                              |
|----------------------------------|--------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `interval-seconds`               | `10`                                                         | AFK autominer. Players with autominer time mine virtually every interval. Create a region: /mine wand, select the area, /autominer setregion \<name\>. Set a warp: /autominer setteleport |
| `permission`                     | `""`                                                         |                                                                                                                                                                                           |
| `max-time-seconds`               | `604800`                                                     |                                                                                                                                                                                           |
| `require-region`                 | `true`                                                       | Region rules: require-region: true -\> must stand in a configured autominer region (or a mine if allow-in-mines is true) require-region: false -\> autominer works anywhere               |
| `allow-in-mines`                 | `false`                                                      |                                                                                                                                                                                           |
| `blocks-per-interval`            | `"20 + efficiency * 0.15"`                                   | Blocks "mined" per interval. Variables: efficiency, fortune (enchant levels), level (pickaxe), prestige, rebirth                                                                          |
| `reward-mine`                    | `""`                                                         | Money uses the average sell price of this mine's blocks. Leave empty to use reward-block's price.                                                                                         |
| `reward-block`                   | `STONE`                                                      |                                                                                                                                                                                           |
| `extra-rewards`                  | `(section)`                                                  | Extra currency per interval. Variable: blocks                                                                                                                                             |
| `extra-rewards.tokens`           | `"blocks * 0.3"`                                             |                                                                                                                                                                                           |
| `count-blocks`                   | `true`                                                       |                                                                                                                                                                                           |
| `pickaxe-progress`               | `true`                                                       |                                                                                                                                                                                           |
| `effects`                        | `(section)`                                                  | 100% packet-based visuals & sounds on each autominer cycle (respects /settings toggles)                                                                                                   |
| `effects.enabled`                | `true`                                                       |                                                                                                                                                                                           |
| `effects.particle`               | `HAPPY_VILLAGER`                                             |                                                                                                                                                                                           |
| `effects.particle-count`         | `14`                                                         |                                                                                                                                                                                           |
| `effects.particle-radius`        | `1.15`                                                       |                                                                                                                                                                                           |
| `effects.accent-particle`        | `ENCHANT`                                                    |                                                                                                                                                                                           |
| `effects.accent-count`           | `12`                                                         |                                                                                                                                                                                           |
| `effects.block-crack-packet`     | `true`                                                       |                                                                                                                                                                                           |
| `effects.cycle-sound`            | `ENTITY_EXPERIENCE_ORB_PICKUP`                               |                                                                                                                                                                                           |
| `effects.cycle-sound-volume`     | `0.35`                                                       |                                                                                                                                                                                           |
| `effects.cycle-sound-pitch`      | `1.4`                                                        |                                                                                                                                                                                           |
| `effects.toggle-on-sound`        | `BLOCK_NOTE_BLOCK_PLING`                                     |                                                                                                                                                                                           |
| `effects.toggle-off-sound`       | `BLOCK_NOTE_BLOCK_BASS`                                      |                                                                                                                                                                                           |
| `effects.buy-sound`              | `ENTITY_PLAYER_LEVELUP`                                      |                                                                                                                                                                                           |
| `effects.teleport-sound`         | `ENTITY_ENDERMAN_TELEPORT`                                   |                                                                                                                                                                                           |
| `buy`                            | `(section)`                                                  |                                                                                                                                                                                           |
| `buy.currency`                   | `tokens`                                                     |                                                                                                                                                                                           |
| `buy.packages`                   | `(section)`                                                  |                                                                                                                                                                                           |
| `menu`                           | `(section)`                                                  |                                                                                                                                                                                           |
| `menu.title`                     | `"<dark_gray>Autominer"`                                     |                                                                                                                                                                                           |
| `voucher-item`                   | `(section)`                                                  |                                                                                                                                                                                           |
| `voucher-item.material`          | `CLOCK`                                                      |                                                                                                                                                                                           |
| `voucher-item.model`             | `"appleprison:autominer_voucher"`                            |                                                                                                                                                                                           |
| `voucher-item.custom-model-data` | `9307`                                                       |                                                                                                                                                                                           |
| `voucher-item.name`              | `"<gold><bold>Autominer Time"`                               |                                                                                                                                                                                           |
| `voucher-item.lore`              | `["<gray>Adds <white>{time}</white> of autominer time", ""…` |                                                                                                                                                                                           |
| `voucher-item.glow`              | `true`                                                       |                                                                                                                                                                                           |
| `regions`                        | `{}`                                                         |                                                                                                                                                                                           |

---

| [← Previous: AntiCheat and staff](AntiCheat-and-staff.md) | Page 18 of 120 · Modules | [Next: Bombs →](Bombs.md) |
|:---|:---:|---:|
