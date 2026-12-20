| [← Previous: Raffle](Raffle.md) | Page 33 of 120 · Modules | [Next: Sockets (crystals and attachments) →](Sockets-crystals-and-attachments.md) |
|:---|:---:|---:|

World bosses with multi-phase progression, packet-based abilities, custom equipment, BossDialog/BossGui (/boss), and top-damager + participation rewards.

Module id `bosses` in `config.yml` · config `bosses.yml`

- Abilities: shockwave, meteor_strike, frost_nova, soul_drain, lightning_storm. Default bosses: rotten-king, crimson-warden, frost-colossus.

## Commands



| Command                    | Aliases | Permission                 | Notes                                  |
|----------------------------|---------|----------------------------|----------------------------------------|
| `/boss`                    | /bosses | \-                         | Main command (commands.yml key `boss`) |
| `/boss list`               |         | \-                         |                                        |
| `/boss spawn <boss>`       |         | `appleprison.admin.bosses` |                                        |
| `/boss kill <boss>`        |         | `appleprison.admin.bosses` |                                        |
| `/boss setlocation <boss>` |         | `appleprison.admin.bosses` | players only                           |
| `/boss reload`             |         | `appleprison.admin.bosses` |                                        |



## Configuration: `bosses.yml`

Keys from the default `bosses.yml`, with the comment written above each key. See [Default files](File-bosses-yml.md) for the full file.



| Key                                              | Default                             | What it does                                                                                                                                                                     |
|--------------------------------------------------|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `min-players`                                    | `1`                                 | ApplePrison — World Bosses Configuration Set spawn locations in-game with /boss setlocation \<id\>. Abilities: shockwave, meteor_strike, frost_nova, soul_drain, lightning_storm |
| `bosses`                                         | `(section)`                         |                                                                                                                                                                                  |
| `bosses.rotten-king`                             | `(section)`                         |                                                                                                                                                                                  |
| `bosses.rotten-king.name`                        | `"<dark_red><bold>The Rotten King"` |                                                                                                                                                                                  |
| `bosses.rotten-king.entity`                      | `ZOMBIE`                            |                                                                                                                                                                                  |
| `bosses.rotten-king.icon`                        | `ZOMBIE_HEAD`                       |                                                                                                                                                                                  |
| `bosses.rotten-king.health`                      | `1000`                              |                                                                                                                                                                                  |
| `bosses.rotten-king.damage`                      | `10`                                |                                                                                                                                                                                  |
| `bosses.rotten-king.speed`                       | `0.27`                              |                                                                                                                                                                                  |
| `bosses.rotten-king.knockback-resistance`        | `0.6`                               |                                                                                                                                                                                  |
| `bosses.rotten-king.scale`                       | `1.35`                              |                                                                                                                                                                                  |
| `bosses.rotten-king.first-spawn-minutes`         | `10`                                |                                                                                                                                                                                  |
| `bosses.rotten-king.respawn-minutes`             | `60`                                |                                                                                                                                                                                  |
| `bosses.rotten-king.bossbar-radius`              | `48`                                |                                                                                                                                                                                  |
| `bosses.rotten-king.bossbar-color`               | `RED`                               |                                                                                                                                                                                  |
| `bosses.rotten-king.leash`                       | `24`                                |                                                                                                                                                                                  |
| `bosses.rotten-king.ability-interval-seconds`    | `12`                                |                                                                                                                                                                                  |
| `bosses.rotten-king.ability-damage`              | `6.0`                               |                                                                                                                                                                                  |
| `bosses.rotten-king.abilities`                   | `[shockwave, soul_drain]`           |                                                                                                                                                                                  |
| `bosses.rotten-king.equipment`                   | `(section)`                         |                                                                                                                                                                                  |
| `bosses.rotten-king.phases`                      | `(section)`                         |                                                                                                                                                                                  |
| `bosses.rotten-king.location`                    | `null`                              |                                                                                                                                                                                  |
| `bosses.rotten-king.rewards`                     | `(section)`                         |                                                                                                                                                                                  |
| `bosses.crimson-warden`                          | `(section)`                         |                                                                                                                                                                                  |
| `bosses.crimson-warden.name`                     | `"<red><bold>Crimson Warden"`       |                                                                                                                                                                                  |
| `bosses.crimson-warden.entity`                   | `WITHER_SKELETON`                   |                                                                                                                                                                                  |
| `bosses.crimson-warden.icon`                     | `WITHER_SKELETON_SKULL`             |                                                                                                                                                                                  |
| `bosses.crimson-warden.health`                   | `1024`                              |                                                                                                                                                                                  |
| `bosses.crimson-warden.damage`                   | `14`                                |                                                                                                                                                                                  |
| `bosses.crimson-warden.speed`                    | `0.29`                              |                                                                                                                                                                                  |
| `bosses.crimson-warden.knockback-resistance`     | `0.75`                              |                                                                                                                                                                                  |
| `bosses.crimson-warden.scale`                    | `1.45`                              |                                                                                                                                                                                  |
| `bosses.crimson-warden.first-spawn-minutes`      | `25`                                |                                                                                                                                                                                  |
| `bosses.crimson-warden.respawn-minutes`          | `90`                                |                                                                                                                                                                                  |
| `bosses.crimson-warden.bossbar-radius`           | `56`                                |                                                                                                                                                                                  |
| `bosses.crimson-warden.bossbar-color`            | `PURPLE`                            |                                                                                                                                                                                  |
| `bosses.crimson-warden.leash`                    | `28`                                |                                                                                                                                                                                  |
| `bosses.crimson-warden.ability-interval-seconds` | `10`                                |                                                                                                                                                                                  |
| `bosses.crimson-warden.ability-damage`           | `8.0`                               |                                                                                                                                                                                  |
| `bosses.crimson-warden.abilities`                | `[meteor_strike, lightning_storm]`  |                                                                                                                                                                                  |
| `bosses.crimson-warden.equipment`                | `(section)`                         |                                                                                                                                                                                  |
| `bosses.crimson-warden.phases`                   | `(section)`                         |                                                                                                                                                                                  |
| `bosses.crimson-warden.location`                 | `null`                              |                                                                                                                                                                                  |
| `bosses.crimson-warden.rewards`                  | `(section)`                         |                                                                                                                                                                                  |
| `bosses.frost-colossus`                          | `(section)`                         |                                                                                                                                                                                  |
| `bosses.frost-colossus.name`                     | `"<aqua><bold>Frost Colossus"`      |                                                                                                                                                                                  |
| `bosses.frost-colossus.entity`                   | `IRON_GOLEM`                        |                                                                                                                                                                                  |
| `bosses.frost-colossus.icon`                     | `PACKED_ICE`                        |                                                                                                                                                                                  |
| `bosses.frost-colossus.health`                   | `1024`                              |                                                                                                                                                                                  |
| `bosses.frost-colossus.damage`                   | `12`                                |                                                                                                                                                                                  |
| `bosses.frost-colossus.speed`                    | `0.24`                              |                                                                                                                                                                                  |
| `bosses.frost-colossus.knockback-resistance`     | `0.9`                               |                                                                                                                                                                                  |
| `bosses.frost-colossus.scale`                    | `1.3`                               |                                                                                                                                                                                  |
| `bosses.frost-colossus.first-spawn-minutes`      | `40`                                |                                                                                                                                                                                  |
| `bosses.frost-colossus.respawn-minutes`          | `120`                               |                                                                                                                                                                                  |
| `bosses.frost-colossus.bossbar-radius`           | `48`                                |                                                                                                                                                                                  |
| `bosses.frost-colossus.bossbar-color`            | `BLUE`                              |                                                                                                                                                                                  |
| `bosses.frost-colossus.leash`                    | `24`                                |                                                                                                                                                                                  |
| `bosses.frost-colossus.ability-interval-seconds` | `14`                                |                                                                                                                                                                                  |
| `bosses.frost-colossus.ability-damage`           | `5.5`                               |                                                                                                                                                                                  |
| `bosses.frost-colossus.abilities`                | `[frost_nova, shockwave]`           |                                                                                                                                                                                  |
| `bosses.frost-colossus.phases`                   | `(section)`                         |                                                                                                                                                                                  |
| `bosses.frost-colossus.location`                 | `null`                              |                                                                                                                                                                                  |
| `bosses.frost-colossus.rewards`                  | `(section)`                         |                                                                                                                                                                                  |

---

| [← Previous: Raffle](Raffle.md) | Page 33 of 120 · Modules | [Next: Sockets (crystals and attachments) →](Sockets-crystals-and-attachments.md) |
|:---|:---:|---:|
