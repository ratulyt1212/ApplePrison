| [← Previous: Scoreboard](Scoreboard.md) | Page 55 of 120 · Modules | [Next: Enchants →](Enchant-list.md) |
|:---|:---:|---:|

Full Discord webhook & auto-updating leaderboard integration. All messages, emojis, fields, footers, channels, and leaderboards are editable in discord.yml.

Module id `discord` in `config.yml` · config `discord.yml`

- Off by default (`modules.discord: false`).

## Commands



| Command                               | Aliases | Permission                  | Notes                                     |
|---------------------------------------|---------|-----------------------------|-------------------------------------------|
| `/discord`                            | /dc     | \-                          | Main command (commands.yml key `discord`) |
| `/discord reload`                     |         | `appleprison.admin.discord` |                                           |
| `/discord test [key]`                 |         | `appleprison.admin.discord` |                                           |
| `/discord leaderboard`                |         | `appleprison.admin.discord` |                                           |
| `/discord announce <title>\|<message>` |         | `appleprison.admin.discord` |                                           |



## Configuration: `discord.yml`

Keys from the default `discord.yml`, with the comment written above each key. See [Default files](File-discord-yml.md) for the full file.



| Key                                 | Default                                                      | What it does                                                                                                                                                                            |
|-------------------------------------|--------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `enabled`                           | `true`                                                       |                                                                                                                                                                                         |
| `webhook-url`                       | `""`                                                         |                                                                                                                                                                                         |
| `username`                          | `"ApplePrison"`                                              | Bot appearance                                                                                                                                                                          |
| `avatar-url`                        | `""`                                                         |                                                                                                                                                                                         |
| `player-avatar-url`                 | `"https://mc-heads.net/avatar/{player}/64"`                  |                                                                                                                                                                                         |
| `footer-text`                       | `"ApplePrison • Prison Network"`                             |                                                                                                                                                                                         |
| `footer-icon-url`                   | `""`                                                         |                                                                                                                                                                                         |
| `timestamp`                         | `true`                                                       |                                                                                                                                                                                         |
| `send-interval-ticks`               | `40`                                                         |                                                                                                                                                                                         |
| `channels`                          | `(section)`                                                  | Optional per-category webhook overrides (leave "" to use the main webhook-url above)                                                                                                    |
| `channels.milestones`               | `""`                                                         |                                                                                                                                                                                         |
| `channels.gangs`                    | `""`                                                         |                                                                                                                                                                                         |
| `channels.events`                   | `""`                                                         |                                                                                                                                                                                         |
| `channels.players`                  | `""`                                                         |                                                                                                                                                                                         |
| `channels.leaderboards`             | `""`                                                         |                                                                                                                                                                                         |
| `channels.staff`                    | `""`                                                         |                                                                                                                                                                                         |
| `leaderboards`                      | `(section)`                                                  | Auto-Updating Discord Leaderboards Posts a rich multi-board embed and edits it in-place using `message-id`. Leave `message-id` empty on first run — the plugin saves it automatically!  |
| `leaderboards.enabled`              | `true`                                                       |                                                                                                                                                                                         |
| `leaderboards.webhook-url`          | `""`                                                         |                                                                                                                                                                                         |
| `leaderboards.message-id`           | `""`                                                         |                                                                                                                                                                                         |
| `leaderboards.interval-seconds`     | `300`                                                        |                                                                                                                                                                                         |
| `leaderboards.top-limit`            | `10`                                                         |                                                                                                                                                                                         |
| `leaderboards.title`                | `"🏆 ApplePrison Live Leaderboards"`                         |                                                                                                                                                                                         |
| `leaderboards.description`          | `"Updated automatically every **5 minutes** • Top **{limit…` |                                                                                                                                                                                         |
| `leaderboards.color`                | `"#2DD4BF"`                                                  |                                                                                                                                                                                         |
| `leaderboards.footer`               | `"ApplePrison Leaderboards"`                                 |                                                                                                                                                                                         |
| `leaderboards.rank-emojis`          | `["🥇", "🥈", "🥉"]`                                         |                                                                                                                                                                                         |
| `leaderboards.line-format`          | `` "{medal} **#{pos}** `{name}` — **{value}**" ``            |                                                                                                                                                                                         |
| `leaderboards.empty-line`           | `"*No entries recorded yet*"`                                |                                                                                                                                                                                         |
| `leaderboards.boards`               | `(section)`                                                  |                                                                                                                                                                                         |
| `messages`                          | `(section)`                                                  | Event Embeds (A-Z)                                                                                                                                                                      |
| `messages.server-start`             | `(section)`                                                  |                                                                                                                                                                                         |
| `messages.server-start.enabled`     | `true`                                                       |                                                                                                                                                                                         |
| `messages.server-start.channel`     | `events`                                                     |                                                                                                                                                                                         |
| `messages.server-start.title`       | `"🟢 Server Online"`                                         |                                                                                                                                                                                         |
| `messages.server-start.description` | `"**ApplePrison** is now online and ready for mining!"`      |                                                                                                                                                                                         |
| `messages.server-start.color`       | `"#22C55E"`                                                  |                                                                                                                                                                                         |
| `messages.server-start.fields`      | `(section)`                                                  |                                                                                                                                                                                         |
| `messages.server-stop`              | `(section)`                                                  |                                                                                                                                                                                         |
| `messages.server-stop.enabled`      | `true`                                                       |                                                                                                                                                                                         |
| `messages.server-stop.channel`      | `events`                                                     |                                                                                                                                                                                         |
| `messages.server-stop.title`        | `"🔴 Server Offline"`                                        |                                                                                                                                                                                         |
| `messages.server-stop.description`  | `"**ApplePrison** is shutting down cleanly."`                |                                                                                                                                                                                         |
| `messages.server-stop.color`        | `"#EF4444"`                                                  |                                                                                                                                                                                         |
| `messages.player-join`              | `(section)`                                                  |                                                                                                                                                                                         |
| `messages.player-join.enabled`      | `false`                                                      |                                                                                                                                                                                         |
| `messages.player-join.channel`      | `players`                                                    |                                                                                                                                                                                         |
| `messages.player-join.title`        | `"➕ Player Joined"`                                         |                                                                                                                                                                                         |
| `messages.player-join.description`  | `"**{player}** connected to the server."`                    |                                                                                                                                                                                         |
| `messages.player-join.thumbnail`    | `"{avatar}"`                                                 |                                                                                                                                                                                         |
| `messages.player-join.color`        | `"#2DD4BF"`                                                  |                                                                                                                                                                                         |
| `messages.player-join.fields`       | `(section)`                                                  |                                                                                                                                                                                         |
| `messages.…`                        | `(section)`                                                  | 12 more entries in the same shape: player-quit, rankup, prestige, rebirth, pickaxe-levelup, gang-create, gang-disband, boost-event, mine-reset, season-reset, anticheat-macro, announce |

---

| [← Previous: Scoreboard](Scoreboard.md) | Page 55 of 120 · Modules | [Next: Enchants →](Enchant-list.md) |
|:---|:---:|---:|
