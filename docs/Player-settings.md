| [← Previous: Web dashboard](Web-dashboard.md) | Page 44 of 120 · Modules | [Next: Leaderboards →](Leaderboards.md) |
|:---|:---:|---:|

Player preferences & toggles (/settings, /setting, /prefs, /preferences).

Module id `settings` in `config.yml` · config `settings.yml`

- 20 toggles players change in `/settings`.

## Commands



| Command                 | Aliases                        | Permission                   | Notes                                      |
|-------------------------|--------------------------------|------------------------------|--------------------------------------------|
| `/settings`             | /setting, /prefs, /preferences | \-                           | Main command (commands.yml key `settings`) |
| `/settings toggle <id>` |                                | \-                           | players only                               |
| `/settings reset`       |                                | \-                           | players only                               |
| `/settings reload`      |                                | `appleprison.admin.settings` |                                            |



## Configuration: `settings.yml`

Keys from the default `settings.yml`, with the comment written above each key. See [Default files](File-settings-yml.md) for the full file.



| Key                                    | Default                                                 | What it does                                                                                                                                                                                                                                                    |
|----------------------------------------|---------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `sounds`                               | `(section)`                                             |                                                                                                                                                                                                                                                                 |
| `sounds.toggle-on`                     | `BLOCK_NOTE_BLOCK_PLING`                                |                                                                                                                                                                                                                                                                 |
| `sounds.toggle-off`                    | `BLOCK_NOTE_BLOCK_BASS`                                 |                                                                                                                                                                                                                                                                 |
| `sounds.reset`                         | `ENTITY_EXPERIENCE_ORB_PICKUP`                          |                                                                                                                                                                                                                                                                 |
| `settings`                             | `(section)`                                             |                                                                                                                                                                                                                                                                 |
| `settings.settings-header`             | `(section)`                                             |                                                                                                                                                                                                                                                                 |
| `settings.settings-header.enabled`     | `true`                                                  |                                                                                                                                                                                                                                                                 |
| `settings.settings-header.name`        | `"Settings Summary Header"`                             |                                                                                                                                                                                                                                                                 |
| `settings.settings-header.description` | `"Show the ON/OFF summary at the top of this menu"`     |                                                                                                                                                                                                                                                                 |
| `settings.settings-header.flag`        | `"settings-show-header"`                                |                                                                                                                                                                                                                                                                 |
| `settings.settings-header.inverted`    | `false`                                                 |                                                                                                                                                                                                                                                                 |
| `settings.settings-header.icon`        | `PAPER`                                                 |                                                                                                                                                                                                                                                                 |
| `settings.actionbar`                   | `(section)`                                             |                                                                                                                                                                                                                                                                 |
| `settings.actionbar.enabled`           | `true`                                                  |                                                                                                                                                                                                                                                                 |
| `settings.actionbar.name`              | `"ActionBar Messages"`                                  |                                                                                                                                                                                                                                                                 |
| `settings.actionbar.description`       | `"Show mining & progression updates above your hotbar"` |                                                                                                                                                                                                                                                                 |
| `settings.actionbar.flag`              | `"mute-actionbar"`                                      |                                                                                                                                                                                                                                                                 |
| `settings.actionbar.inverted`          | `true`                                                  |                                                                                                                                                                                                                                                                 |
| `settings.actionbar.icon`              | `OAK_SIGN`                                              |                                                                                                                                                                                                                                                                 |
| `settings.titles`                      | `(section)`                                             |                                                                                                                                                                                                                                                                 |
| `settings.titles.enabled`              | `true`                                                  |                                                                                                                                                                                                                                                                 |
| `settings.titles.name`                 | `"Title Popups"`                                        |                                                                                                                                                                                                                                                                 |
| `settings.titles.description`          | `"Show rankup, prestige, and event title popups"`       |                                                                                                                                                                                                                                                                 |
| `settings.titles.flag`                 | `"mute-title"`                                          |                                                                                                                                                                                                                                                                 |
| `settings.titles.inverted`             | `true`                                                  |                                                                                                                                                                                                                                                                 |
| `settings.titles.icon`                 | `NAME_TAG`                                              |                                                                                                                                                                                                                                                                 |
| `settings.…`                           | `(section)`                                             | 17 more entries in the same shape: sounds, enchant-msgs, enchant-fx, pet, cf-broadcasts, dialogs, fair-details, hide-maxed-enchants, popups, virtual-breaking, milestone-bar, momentum-hud, pet-particles, trade-requests, autosell, auto-rankup, auto-prestige |

---

| [← Previous: Web dashboard](Web-dashboard.md) | Page 44 of 120 · Modules | [Next: Leaderboards →](Leaderboards.md) |
|:---|:---:|---:|
