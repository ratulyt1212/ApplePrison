| [← Previous: Robots](Robots.md) | Page 23 of 120 · Modules | [Next: Private mines →](Private-mines.md) |
|:---|:---:|---:|

Armor sets that grant multipliers, potion effects, and upgradeable tiers.

Module id `armor` in `config.yml` · config `armor.yml`

- Default sets: orchard, crimson, golden, frostbyte, voidwalker.

## Commands



| Command                                                     | Aliases | Permission                | Notes                                   |
|-------------------------------------------------------------|---------|---------------------------|-----------------------------------------|
| `/prisonarmor`                                              | /parmor | \-                        | Main command (commands.yml key `armor`) |
| `/prisonarmor list`                                         |         | \-                        |                                         |
| `/prisonarmor preview <set>`                                |         | \-                        | players only                            |
| `/prisonarmor give <player> <set> [piece\|all]`              |         | `appleprison.admin.armor` |                                         |
| `/prisonarmor givelevel <player> <set> <piece\|all> <level>` |         | `appleprison.admin.armor` |                                         |
| `/prisonarmor setlevel <player> <set> <piece\|all> <level>`  |         | `appleprison.admin.armor` |                                         |
| `/prisonarmor reload`                                       |         | `appleprison.admin.armor` |                                         |



## Configuration: `armor.yml`

Keys from the default `armor.yml`, with the comment written above each key. See [Default files](File-armor-yml.md) for the full file.



| Key                        | Default                                 | What it does |
|----------------------------|-----------------------------------------|--------------|
| `soulbound`                | `true`                                  |              |
| `keep-on-death`            | `true`                                  |              |
| `prevent-container-store`  | `false`                                 |              |
| `bonus-line`               | `"&8┃ &f{pieces} pcs: &#FFD000{bonus}"` |              |
| `sets`                     | `(section)`                             |              |
| `sets.orchard`             | `(section)`                             |              |
| `sets.orchard.display`     | `"&#3FA34DOrchard"`                     |              |
| `sets.orchard.effects`     | `(section)`                             |              |
| `sets.orchard.shop`        | `(section)`                             |              |
| `sets.orchard.upgrade`     | `(section)`                             |              |
| `sets.orchard.pieces`      | `(section)`                             |              |
| `sets.orchard.bonuses`     | `(section)`                             |              |
| `sets.crimson`             | `(section)`                             |              |
| `sets.crimson.display`     | `"&#C81E28Crimson"`                     |              |
| `sets.crimson.effects`     | `(section)`                             |              |
| `sets.crimson.shop`        | `(section)`                             |              |
| `sets.crimson.upgrade`     | `(section)`                             |              |
| `sets.crimson.pieces`      | `(section)`                             |              |
| `sets.crimson.bonuses`     | `(section)`                             |              |
| `sets.golden`              | `(section)`                             |              |
| `sets.golden.display`      | `"&#FFD700Golden Harvest"`              |              |
| `sets.golden.permission`   | `appleprison.armor.golden`              |              |
| `sets.golden.give-on-join` | `true`                                  |              |
| `sets.golden.effects`      | `(section)`                             |              |
| `sets.golden.shop`         | `(section)`                             |              |
| `sets.golden.upgrade`      | `(section)`                             |              |
| `sets.golden.pieces`       | `(section)`                             |              |
| `sets.golden.bonuses`      | `(section)`                             |              |
| `sets.frostbyte`           | `(section)`                             |              |
| `sets.frostbyte.display`   | `"&#5DDCFFFrostbyte"`                   |              |
| `sets.frostbyte.effects`   | `(section)`                             |              |
| `sets.frostbyte.shop`      | `(section)`                             |              |
| `sets.frostbyte.upgrade`   | `(section)`                             |              |
| `sets.frostbyte.pieces`    | `(section)`                             |              |
| `sets.frostbyte.bonuses`   | `(section)`                             |              |
| `sets.voidwalker`          | `(section)`                             |              |
| `sets.voidwalker.display`  | `"&#B366FFVoidwalker"`                  |              |
| `sets.voidwalker.effects`  | `(section)`                             |              |
| `sets.voidwalker.shop`     | `(section)`                             |              |
| `sets.voidwalker.upgrade`  | `(section)`                             |              |
| `sets.voidwalker.pieces`   | `(section)`                             |              |
| `sets.voidwalker.bonuses`  | `(section)`                             |              |

---

| [← Previous: Robots](Robots.md) | Page 23 of 120 · Modules | [Next: Private mines →](Private-mines.md) |
|:---|:---:|---:|
