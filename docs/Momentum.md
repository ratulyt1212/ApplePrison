| [← Previous: Player vaults](Player-vaults.md) | Page 37 of 120 · Modules | [Next: Mine bosses →](Mine-bosses.md) |
|:---|:---:|---:|

Momentum: mining without stopping builds a streak that raises multipliers tier by tier, with live BossBar HUD, ActionBar alerts, tier sounds, Dialog/GUI menus, and smooth or tier-step decay.

Module id `momentum` in `config.yml` · config `momentum.yml`

## Commands



| Command                           | Aliases | Permission                   | Notes                                      |
|-----------------------------------|---------|------------------------------|--------------------------------------------|
| `/momentum`                       | /mom    | \-                           | Main command (commands.yml key `momentum`) |
| `/momentum status`                |         | \-                           | players only                               |
| `/momentum toggle`                |         | \-                           | players only                               |
| `/momentum set <player> <amount>` |         | `appleprison.admin.momentum` |                                            |
| `/momentum add <player> <amount>` |         | `appleprison.admin.momentum` |                                            |
| `/momentum reset <player>`        |         | `appleprison.admin.momentum` |                                            |
| `/momentum reload`                |         | `appleprison.admin.momentum` |                                            |



## Configuration: `momentum.yml`

Keys from the default `momentum.yml`, with the comment written above each key. See [Default files](File-momentum-yml.md) for the full file.



| Key                       | Default                                                      | What it does                                                                                                                                                     |
|---------------------------|--------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `gain-per-block`          | `1`                                                          | Mining momentum: keep mining to climb tiers, stop and it decays.                                                                                                 |
| `scale-by-blocks`         | `false`                                                      |                                                                                                                                                                  |
| `grace-seconds`           | `3`                                                          |                                                                                                                                                                  |
| `decay-mode`              | `"smooth"`                                                   | Decay mode: "smooth" - subtracts decay-per-second every second after grace-seconds "tier-step" - drops one tier every decay-interval-seconds after grace-seconds |
| `decay-per-second`        | `8`                                                          |                                                                                                                                                                  |
| `decay-interval-seconds`  | `5`                                                          |                                                                                                                                                                  |
| `max`                     | `1500`                                                       |                                                                                                                                                                  |
| `bossbar`                 | `(section)`                                                  |                                                                                                                                                                  |
| `bossbar.enabled`         | `true`                                                       |                                                                                                                                                                  |
| `bossbar.default-color`   | `"YELLOW"`                                                   |                                                                                                                                                                  |
| `bossbar.default-overlay` | `"PROGRESS"`                                                 |                                                                                                                                                                  |
| `bossbar.warmup-title`    | `"&#FF8A00ᴍᴏᴍᴇɴᴛᴜᴍ &8• &7Warming Up &8(&#FFD000{value}&7/&…` |                                                                                                                                                                  |
| `bossbar.default-title`   | `"&#FF8A00ᴍᴏᴍᴇɴᴛᴜᴍ &8• {level} &8(&#FFD000{value}&7/&f{max…` |                                                                                                                                                                  |
| `levels`                  | `(section)`                                                  |                                                                                                                                                                  |
| `levels.warm`             | `(section)`                                                  |                                                                                                                                                                  |
| `levels.warm.required`    | `100`                                                        |                                                                                                                                                                  |
| `levels.warm.name`        | `"&#FFD000Warm"`                                             |                                                                                                                                                                  |
| `levels.warm.bonuses`     | `{tokens: 1.05}`                                             |                                                                                                                                                                  |
| `levels.warm.bossbar`     | `(section)`                                                  |                                                                                                                                                                  |
| `levels.warm.sound`       | `"entity.experience_orb.pickup 0.7 1.1"`                     |                                                                                                                                                                  |
| `levels.hot`              | `(section)`                                                  |                                                                                                                                                                  |
| `levels.hot.required`     | `400`                                                        |                                                                                                                                                                  |
| `levels.hot.name`         | `"&#FF8A00Hot"`                                              |                                                                                                                                                                  |
| `levels.hot.bonuses`      | `{tokens: 1.1, money: 1.05}`                                 |                                                                                                                                                                  |
| `levels.hot.bossbar`      | `(section)`                                                  |                                                                                                                                                                  |
| `levels.hot.sound`        | `"entity.experience_orb.pickup 0.8 1.3"`                     |                                                                                                                                                                  |
| `levels.blazing`          | `(section)`                                                  |                                                                                                                                                                  |
| `levels.blazing.required` | `900`                                                        |                                                                                                                                                                  |
| `levels.blazing.name`     | `"&#FF6B6BBlazing"`                                          |                                                                                                                                                                  |
| `levels.blazing.bonuses`  | `{tokens: 1.2, money: 1.1, procs: 1.05}`                     |                                                                                                                                                                  |
| `levels.blazing.bossbar`  | `(section)`                                                  |                                                                                                                                                                  |
| `levels.blazing.sound`    | `"entity.player.levelup 0.7 1.2"`                            |                                                                                                                                                                  |
| `levels.inferno`          | `(section)`                                                  |                                                                                                                                                                  |
| `levels.inferno.required` | `1400`                                                       |                                                                                                                                                                  |
| `levels.inferno.name`     | `"&#FF4B4BInferno"`                                          |                                                                                                                                                                  |
| `levels.inferno.bonuses`  | `{tokens: 1.35, money: 1.2, procs: 1.1}`                     |                                                                                                                                                                  |
| `levels.inferno.bossbar`  | `(section)`                                                  |                                                                                                                                                                  |
| `levels.inferno.sound`    | `"entity.player.levelup 0.9 1.4"`                            |                                                                                                                                                                  |

---

| [← Previous: Player vaults](Player-vaults.md) | Page 37 of 120 · Modules | [Next: Mine bosses →](Mine-bosses.md) |
|:---|:---:|---:|
