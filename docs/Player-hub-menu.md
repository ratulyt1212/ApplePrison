| [← Previous: Ascension](Ascension.md) | Page 52 of 120 · Modules | [Next: Studio (in-game editor) →](Studio-in-game-editor.md) |
|:---|:---:|---:|

Customizable Player Hub (/menu, /hub, /prison) supporting Native 1.21.6+ Dialogs, Chest GUIs, Bedrock Forms, and in-game client UI/language customization.

Module id `menu` in `config.yml` · config `menu.yml`

## Commands



| Command           | Aliases               | Permission               | Notes                                  |
|-------------------|-----------------------|--------------------------|----------------------------------------|
| `/menu`           | /hub, /prison, /menus | `appleprison.menu`       | Main command (commands.yml key `menu`) |
| `/menu customize` |                       | `appleprison.menu`       |                                        |
| `/menu reload`    |                       | `appleprison.admin.menu` |                                        |



## Configuration: `menu.yml`

Keys from the default `menu.yml`, with the comment written above each key. See [Default files](File-menu-yml.md) for the full file.



| Key                                  | Default                      | What it does                                                                                                                                                                                            |
|--------------------------------------|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `use-dialog`                         | `true`                       |                                                                                                                                                                                                         |
| `entries`                            | `(section)`                  |                                                                                                                                                                                                         |
| `entries.mines`                      | `(section)`                  |                                                                                                                                                                                                         |
| `entries.mines.enabled`              | `true`                       |                                                                                                                                                                                                         |
| `entries.mines.slot`                 | `10`                         |                                                                                                                                                                                                         |
| `entries.mines.material`             | `IRON_PICKAXE`               |                                                                                                                                                                                                         |
| `entries.mines.glow`                 | `false`                      |                                                                                                                                                                                                         |
| `entries.mines.name`                 | `"&#5DDCFFᴍɪɴᴇꜱ"`            |                                                                                                                                                                                                         |
| `entries.mines.lore`                 | `(section)`                  |                                                                                                                                                                                                         |
| `entries.mines.command`              | `"mines"`                    |                                                                                                                                                                                                         |
| `entries.mines.require-module`       | `"mines"`                    |                                                                                                                                                                                                         |
| `entries.enchants`                   | `(section)`                  |                                                                                                                                                                                                         |
| `entries.enchants.enabled`           | `true`                       |                                                                                                                                                                                                         |
| `entries.enchants.slot`              | `11`                         |                                                                                                                                                                                                         |
| `entries.enchants.material`          | `ENCHANTED_BOOK`             |                                                                                                                                                                                                         |
| `entries.enchants.glow`              | `true`                       |                                                                                                                                                                                                         |
| `entries.enchants.name`              | `"&#B36BFFᴘɪᴄᴋᴀxᴇ ᴇɴᴄʜᴀɴᴛꜱ"` |                                                                                                                                                                                                         |
| `entries.enchants.lore`              | `(section)`                  |                                                                                                                                                                                                         |
| `entries.enchants.command`           | `"enchants"`                 |                                                                                                                                                                                                         |
| `entries.enchants.require-module`    | `"enchants"`                 |                                                                                                                                                                                                         |
| `entries.progression`                | `(section)`                  |                                                                                                                                                                                                         |
| `entries.progression.enabled`        | `true`                       |                                                                                                                                                                                                         |
| `entries.progression.slot`           | `12`                         |                                                                                                                                                                                                         |
| `entries.progression.material`       | `EXPERIENCE_BOTTLE`          |                                                                                                                                                                                                         |
| `entries.progression.name`           | `"&#FFD000ʀᴀɴᴋꜱ & ᴘʀᴇꜱᴛɪɢᴇ"` |                                                                                                                                                                                                         |
| `entries.progression.lore`           | `(section)`                  |                                                                                                                                                                                                         |
| `entries.progression.command`        | `"progression"`              |                                                                                                                                                                                                         |
| `entries.progression.require-module` | `"progression"`              |                                                                                                                                                                                                         |
| `entries.…`                          | `(section)`                  | 18 more entries in the same shape: ascension, private-mine, milestones, trade-arena, battlepass, daily, quests, jobs, pets, robots, shop, vaults, gangs, tournaments, orbs, events, leaderboards, stats |

---

| [← Previous: Ascension](Ascension.md) | Page 52 of 120 · Modules | [Next: Studio (in-game editor) →](Studio-in-game-editor.md) |
|:---|:---:|---:|
