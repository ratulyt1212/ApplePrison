| [← Previous: Studio (in-game editor)](Studio-in-game-editor.md) | Page 54 of 120 · Modules | [Next: Discord →](Discord.md) |
|:---|:---:|---:|

Sidebar scoreboard driven by scoreboard.yml. Each board picks players by world, region-free permission and priority; titles can animate; every line takes MiniMessage, legacy colours, ApplePrison and PlaceholderAPI placeholders. Players hide it with /scoreboard toggle (kept in their profile).

Module id `scoreboard` in `config.yml` · config `scoreboard.yml`

- Idle on Folia.
- The highest priority board that matches the player's world and permission is shown. Add-ons can change it with ScoreboardShowEvent.

## Commands



| Command              | Aliases     | Permission                   | Notes                                        |
|----------------------|-------------|------------------------------|----------------------------------------------|
| `/scoreboard`        | /sb, /board | `appleprison.scoreboard.use` | Main command (commands.yml key `scoreboard`) |
| `/scoreboard toggle` |             | `appleprison.scoreboard.use` | players only                                 |
| `/scoreboard on`     |             | `appleprison.scoreboard.use` | players only                                 |
| `/scoreboard off`    |             | `appleprison.scoreboard.use` | players only                                 |



## Configuration: `scoreboard.yml`

Keys from the default `scoreboard.yml`, with the comment written above each key. See [Default files](File-scoreboard-yml.md) for the full file.



| Key                                   | Default                          | What it does                                                                                                                                                                                                                                   |
|---------------------------------------|----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `update-interval-ticks`               | `20`                             | How often lines refresh, in ticks (20 = 1 second). A board may set its own update-interval-ticks.                                                                                                                                              |
| `default-shown`                       | `true`                           | Whether new players see the scoreboard before they toggle it.                                                                                                                                                                                  |
| `hide-numbers`                        | `true`                           | Hide the red score numbers on the right (Minecraft 1.20.3+ clients).                                                                                                                                                                           |
| `disabled-worlds`                     | `[]`                             | Worlds where no ApplePrison scoreboard is shown (so another plugin's board can show there).                                                                                                                                                    |
| `boards`                              | `(section)`                      | The highest priority board whose worlds and permission match a player is shown. worlds: \[\] empty = every world permission: "" empty = everyone title: one line, or a list of frames that cycle every title-interval-ticks enabled: false tu… |
| `boards.default`                      | `(section)`                      |                                                                                                                                                                                                                                                |
| `boards.default.priority`             | `0`                              |                                                                                                                                                                                                                                                |
| `boards.default.worlds`               | `[]`                             |                                                                                                                                                                                                                                                |
| `boards.default.permission`           | `""`                             |                                                                                                                                                                                                                                                |
| `boards.default.title-interval-ticks` | `10`                             |                                                                                                                                                                                                                                                |
| `boards.default.title`                | `(section)`                      |                                                                                                                                                                                                                                                |
| `boards.default.lines`                | `(section)`                      |                                                                                                                                                                                                                                                |
| `boards.private-mine`                 | `(section)`                      |                                                                                                                                                                                                                                                |
| `boards.private-mine.priority`        | `10`                             |                                                                                                                                                                                                                                                |
| `boards.private-mine.worlds`          | `[appleprison_pmines]`           |                                                                                                                                                                                                                                                |
| `boards.private-mine.permission`      | `""`                             |                                                                                                                                                                                                                                                |
| `boards.private-mine.title`           | `"<gold><bold>Private Mine"`     |                                                                                                                                                                                                                                                |
| `boards.private-mine.lines`           | `(section)`                      |                                                                                                                                                                                                                                                |
| `boards.staff`                        | `(section)`                      |                                                                                                                                                                                                                                                |
| `boards.staff.enabled`                | `false`                          |                                                                                                                                                                                                                                                |
| `boards.staff.priority`               | `100`                            |                                                                                                                                                                                                                                                |
| `boards.staff.worlds`                 | `[]`                             |                                                                                                                                                                                                                                                |
| `boards.staff.permission`             | `"appleprison.scoreboard.staff"` |                                                                                                                                                                                                                                                |
| `boards.staff.title`                  | `"<red><bold>Staff"`             |                                                                                                                                                                                                                                                |
| `boards.staff.lines`                  | `(section)`                      |                                                                                                                                                                                                                                                |

---

| [← Previous: Studio (in-game editor)](Studio-in-game-editor.md) | Page 54 of 120 · Modules | [Next: Discord →](Discord.md) |
|:---|:---:|---:|
