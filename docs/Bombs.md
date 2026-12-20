| [← Previous: Autominer](Autominer.md) | Page 19 of 120 · Modules | [Next: Gangs →](Gangs.md) |
|:---|:---:|---:|

Prison Bombs: packet-like non-persistent projectiles + TextDisplay countdowns, enchant/fortune/autosell integration, and Shop GUI/Dialog.

Module id `bombs` in `config.yml` · config `bombs.yml`

- Default bombs: small, large and apple.

## Commands



| Command                               | Aliases | Permission                | Notes                                  |
|---------------------------------------|---------|---------------------------|----------------------------------------|
| `/bomb`                               | /bombs  | \-                        | Main command (commands.yml key `bomb`) |
| `/bomb shop`                          |         | \-                        | players only                           |
| `/bomb give <player> <type> [amount]` |         | `appleprison.admin.bombs` |                                        |
| `/bomb list`                          |         | `appleprison.admin.bombs` |                                        |
| `/bomb reload`                        |         | `appleprison.admin.bombs` |                                        |



## Configuration: `bombs.yml`

Keys from the default `bombs.yml`, with the comment written above each key. See [Default files](File-bombs-yml.md) for the full file.



| Key                                  | Default                  | What it does |
|--------------------------------------|--------------------------|--------------|
| `max-blocks`                         | `15000`                  |              |
| `hologram-countdown`                 | `true`                   |              |
| `trigger-on-drop`                    | `false`                  |              |
| `bombs`                              | `(section)`              |              |
| `bombs.small`                        | `(section)`              |              |
| `bombs.small.radius`                 | `3`                      |              |
| `bombs.small.shape`                  | `SPHERE`                 |              |
| `bombs.small.fuse-ticks`             | `40`                     |              |
| `bombs.small.throw-velocity`         | `1.1`                    |              |
| `bombs.small.cooldown-seconds`       | `3`                      |              |
| `bombs.small.apply-pickaxe-enchants` | `true`                   |              |
| `bombs.small.drop-sound`             | `entity.snowball.throw`  |              |
| `bombs.small.explode-sound`          | `entity.generic.explode` |              |
| `bombs.small.particle`               | `SMOKE`                  |              |
| `bombs.small.shop`                   | `(section)`              |              |
| `bombs.small.item`                   | `(section)`              |              |
| `bombs.large`                        | `(section)`              |              |
| `bombs.large.radius`                 | `6`                      |              |
| `bombs.large.shape`                  | `SPHERE`                 |              |
| `bombs.large.fuse-ticks`             | `50`                     |              |
| `bombs.large.throw-velocity`         | `1.0`                    |              |
| `bombs.large.cooldown-seconds`       | `5`                      |              |
| `bombs.large.apply-pickaxe-enchants` | `true`                   |              |
| `bombs.large.drop-sound`             | `entity.snowball.throw`  |              |
| `bombs.large.explode-sound`          | `entity.generic.explode` |              |
| `bombs.large.particle`               | `FLAME`                  |              |
| `bombs.large.shop`                   | `(section)`              |              |
| `bombs.large.item`                   | `(section)`              |              |
| `bombs.apple`                        | `(section)`              |              |
| `bombs.apple.radius`                 | `9`                      |              |
| `bombs.apple.shape`                  | `SPHERE`                 |              |
| `bombs.apple.fuse-ticks`             | `60`                     |              |
| `bombs.apple.throw-velocity`         | `0.9`                    |              |
| `bombs.apple.cooldown-seconds`       | `10`                     |              |
| `bombs.apple.apply-pickaxe-enchants` | `true`                   |              |
| `bombs.apple.drop-sound`             | `entity.snowball.throw`  |              |
| `bombs.apple.explode-sound`          | `entity.generic.explode` |              |
| `bombs.apple.particle`               | `CRIT`                   |              |
| `bombs.apple.shop`                   | `(section)`              |              |
| `bombs.apple.item`                   | `(section)`              |              |

---

| [← Previous: Autominer](Autominer.md) | Page 19 of 120 · Modules | [Next: Gangs →](Gangs.md) |
|:---|:---:|---:|
