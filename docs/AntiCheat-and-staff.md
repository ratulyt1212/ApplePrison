| [← Previous: Mining, selling and backpack](Mining-selling-and-backpack.md) | Page 17 of 120 · Modules | [Next: Autominer →](Autominer.md) |
|:---|:---:|---:|

Unified Prison AntiCheat + Staff Moderation module. Tailored for ApplePrison (custom enchant-safe, Folia-safe, Paper + Geyser/Bedrock compatible).

Module id `anticheat` in `config.yml` · config `anticheat.yml`

- Checks: fastbreak, nuker, autoclicker, reach, killaura, fly, speed. It knows about enchants so they do not flag.
- Presence check (`/verify`), shadow mode, alerts.
- Staff tools: staff mode, vanish, freeze, inspect, staff chat, reports.

## Commands



| Command                 | Aliases                    | Permission                    | Notes                                       |
|-------------------------|----------------------------|-------------------------------|---------------------------------------------|
| `/apac`                 | /ac, /prisonac, /anticheat | `appleprison.admin.anticheat` | Main command (commands.yml key `apac`)      |
| `/apac check <player>`  |                            | `appleprison.admin.anticheat` |                                             |
| `/apac status <player>` |                            | `appleprison.admin.anticheat` |                                             |
| `/apac alerts`          |                            | `appleprison.admin.alerts`    | players only                                |
| `/apac shadow`          |                            | `appleprison.admin.anticheat` |                                             |
| `/apac clear <player>`  |                            | `appleprison.admin.anticheat` |                                             |
| `/apac reload`          |                            | `appleprison.admin.anticheat` |                                             |
| `/verify`               | /captcha                   | \-                            | Main command (commands.yml key `verify`)    |
| `/staff`                | /staffmode                 | `appleprison.staff`           | Main command (commands.yml key `staff`)     |
| `/vanish`               | /v                         | `appleprison.staff`           | Main command (commands.yml key `vanish`)    |
| `/freeze`               | /ss                        | `appleprison.staff`           | Main command (commands.yml key `freeze`)    |
| `/inspect`              | /invsee                    | `appleprison.staff`           | Main command (commands.yml key `inspect`)   |
| `/sc`                   | /staffchat                 | `appleprison.staff`           | Main command (commands.yml key `staffchat`) |
| `/report`               |                            | \-                            | Main command (commands.yml key `report`)    |



## Configuration: `anticheat.yml`

Keys from the default `anticheat.yml`, with the comment written above each key. See [Default files](File-anticheat-yml.md) for the full file.



| Key                                     | Default                                                      | What it does |
|-----------------------------------------|--------------------------------------------------------------|--------------|
| `min-tps`                               | `18.0`                                                       |              |
| `max-ping`                              | `600`                                                        |              |
| `shadow-mode`                           | `false`                                                      |              |
| `vl-decay-per-minute`                   | `3.0`                                                        |              |
| `skip-worlds`                           | `[]`                                                         |              |
| `alerts`                                | `(section)`                                                  |              |
| `alerts.min-vl`                         | `1.0`                                                        |              |
| `alerts.cooldown-millis`                | `1200`                                                       |              |
| `alerts.console`                        | `true`                                                       |              |
| `alerts.format`                         | `"&#FF6B6B&lAC &8┃ &f{player} &7flagged &#FFD700{check} &8…` |              |
| `checks`                                | `(section)`                                                  |              |
| `checks.fastbreak`                      | `(section)`                                                  |              |
| `checks.fastbreak.enabled`              | `true`                                                       |              |
| `checks.fastbreak.mitigate`             | `true`                                                       |              |
| `checks.fastbreak.max-per-second`       | `120`                                                        |              |
| `checks.fastbreak.punish-vl`            | `60`                                                         |              |
| `checks.fastbreak.punish-command`       | `"[kick]"`                                                   |              |
| `checks.nuker`                          | `(section)`                                                  |              |
| `checks.nuker.enabled`                  | `true`                                                       |              |
| `checks.nuker.mitigate`                 | `true`                                                       |              |
| `checks.nuker.max-angle`                | `120.0`                                                      |              |
| `checks.nuker.punish-vl`                | `50`                                                         |              |
| `checks.nuker.punish-command`           | `"[kick]"`                                                   |              |
| `checks.autoclicker`                    | `(section)`                                                  |              |
| `checks.autoclicker.enabled`            | `true`                                                       |              |
| `checks.autoclicker.mitigate`           | `false`                                                      |              |
| `checks.autoclicker.max-cps`            | `25`                                                         |              |
| `checks.autoclicker.hard-max-cps`       | `40`                                                         |              |
| `checks.autoclicker.sustained-seconds`  | `3`                                                          |              |
| `checks.autoclicker.ignore-mine-clicks` | `true`                                                       |              |
| `checks.autoclicker.consistency-check`  | `true`                                                       |              |
| `checks.autoclicker.sample-size`        | `20`                                                         |              |
| `checks.autoclicker.min-stddev-ms`      | `4.5`                                                        |              |
| `checks.autoclicker.punish-vl`          | `60`                                                         |              |
| `checks.autoclicker.punish-command`     | `"[kick]"`                                                   |              |
| `checks.reach`                          | `(section)`                                                  |              |
| `checks.reach.enabled`                  | `true`                                                       |              |
| `checks.reach.mitigate`                 | `true`                                                       |              |
| `checks.reach.max-reach`                | `4.5`                                                        |              |
| `checks.reach.punish-vl`                | `30`                                                         |              |
| `checks.reach.punish-command`           | `"[kick]"`                                                   |              |
| `checks.killaura`                       | `(section)`                                                  |              |
| `checks.killaura.enabled`               | `true`                                                       |              |
| `checks.killaura.mitigate`              | `true`                                                       |              |
| `checks.killaura.max-targets-per-tick`  | `1`                                                          |              |
| `checks.killaura.punish-vl`             | `30`                                                         |              |
| `checks.killaura.punish-command`        | `"[kick]"`                                                   |              |
| `checks.fly`                            | `(section)`                                                  |              |
| `checks.fly.enabled`                    | `true`                                                       |              |
| `checks.fly.mitigate`                   | `true`                                                       |              |
| `checks.fly.max-air-ticks`              | `30`                                                         |              |
| `checks.fly.punish-vl`                  | `50`                                                         |              |
| `checks.fly.punish-command`             | `"[kick]"`                                                   |              |
| `checks.speed`                          | `(section)`                                                  |              |
| `checks.speed.enabled`                  | `true`                                                       |              |
| `checks.speed.mitigate`                 | `true`                                                       |              |
| `checks.speed.base-max-per-move`        | `1.15`                                                       |              |
| `checks.speed.punish-vl`                | `50`                                                         |              |
| `checks.speed.punish-command`           | `"[kick]"`                                                   |              |
| `presence-check`                        | `(section)`                                                  |              |
| `presence-check.enabled`                | `true`                                                       |              |
| `presence-check.after-minutes`          | `25`                                                         |              |
| `presence-check.random-extra-minutes`   | `15`                                                         |              |
| `presence-check.break-minutes`          | `3`                                                          |              |
| `presence-check.reopen-seconds`         | `3`                                                          |              |
| `presence-check.alert-after-fails`      | `3`                                                          |              |
| `menu`                                  | `(section)`                                                  |              |
| `menu.title`                            | `"<dark_gray>Are you there?"`                                |              |
| `staff`                                 | `(section)`                                                  |              |
| `staff.chat-format`                     | `"&#4ECDC4&lSTAFF &8┃ &f{player}&7: &f{message}"`            |              |
| `staff.report-format`                   | `"&#FFD700&lREPORT &8┃ &f{reporter} &7reported &#FF6B6B{ta…` |              |
| `staff.freeze-quit-commands`            | `(section)`                                                  |              |

---

| [← Previous: Mining, selling and backpack](Mining-selling-and-backpack.md) | Page 17 of 120 · Modules | [Next: Autominer →](Autominer.md) |
|:---|:---:|---:|
