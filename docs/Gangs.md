| [← Previous: Bombs](Bombs.md) | Page 20 of 120 · Modules | [Next: Events →](Events.md) |
|:---|:---:|---:|

Gangs: roles, invites, chat/ally-chat, bank, upgrades, diplomacy, HQ/rally, bounties, leveling, and top.

Module id `gangs` in `config.yml` · config `gangs.yml`

- Roles, invites, gang and ally chat, bank, upgrades, allies and rivals, bounties, levels, HQ and rally, top lists by value, level, kills and bank.

## Commands



| Command                                        | Aliases    | Permission                | Notes                                      |
|------------------------------------------------|------------|---------------------------|--------------------------------------------|
| `/gang`                                        | /g, /gangs | \-                        | Main command (commands.yml key `gang`)     |
| `/gang help`                                   |            | \-                        | players only                               |
| `/gang create <name>`                          |            | `appleprison.gang.create` | players only                               |
| `/gang join <gang>`                            |            | \-                        | players only                               |
| `/gang invite <player>`                        |            | \-                        | players only                               |
| `/gang accept [gang]`                          |            | \-                        | players only                               |
| `/gang leave`                                  |            | \-                        | players only                               |
| `/gang kick <player>`                          |            | \-                        | players only                               |
| `/gang promote <player>`                       |            | \-                        | players only                               |
| `/gang demote <player>`                        |            | \-                        | players only                               |
| `/gang setrole <player> <role>`                |            | \-                        | players only                               |
| `/gang transfer <player>`                      |            | \-                        | players only                               |
| `/gang rename <name>`                          |            | \-                        | players only                               |
| `/gang tag <tag>`                              |            | \-                        | players only                               |
| `/gang desc <text>`                            |            | \-                        | players only                               |
| `/gang color`                                  |            | \-                        | players only                               |
| `/gang icon`                                   |            | \-                        | players only                               |
| `/gang open`                                   |            | \-                        | players only                               |
| `/gang pvp`                                    |            | \-                        | players only                               |
| `/gang disband`                                |            | \-                        | players only                               |
| `/gang chat [msg]`                             |            | \-                        | players only                               |
| `/gang allychat [msg]`                         |            | \-                        | players only                               |
| `/gang sethome`                                |            | \-                        | players only                               |
| `/gang sethq`                                  |            | \-                        | players only                               |
| `/gang delhome`                                |            | \-                        | players only                               |
| `/gang delhq`                                  |            | \-                        | players only                               |
| `/gang home`                                   |            | \-                        | players only                               |
| `/gang hq`                                     |            | \-                        | players only                               |
| `/gang rally`                                  |            | \-                        | players only                               |
| `/gang bank`                                   |            | \-                        | players only                               |
| `/gang deposit <currency> <amount>`            |            | \-                        | players only                               |
| `/gang withdraw <currency> <amount>`           |            | \-                        | players only                               |
| `/gang upgrades`                               |            | \-                        | players only                               |
| `/gang settings`                               |            | \-                        | players only                               |
| `/gang stats`                                  |            | \-                        | players only                               |
| `/gang diplomacy`                              |            | \-                        | players only                               |
| `/gang ally <request\|accept\|revoke> <gang>`    |            | \-                        | players only                               |
| `/gang rival <set\|remove> <gang>`              |            | \-                        | players only                               |
| `/gang bounty [place <gang> <amount>]`         |            | \-                        | players only                               |
| `/gang info [gang\|player]`                     |            | \-                        |                                            |
| `/gang top [value\|level\|kills\|bank]`           |            | \-                        |                                            |
| `/gang adminmenu`                              |            | `appleprison.admin.gangs` | players only                               |
| `/gang value <add\|remove\|set> <gang> <amount>` |            | `appleprison.admin.gangs` |                                            |
| `/gang admin <subcommand>`                     |            | `appleprison.admin.gangs` |                                            |
| `/gc`                                          | /gangchat  | \-                        | Main command (commands.yml key `gangchat`) |
| `/allychat`                                    | /achat     | \-                        | Main command (commands.yml key `allychat`) |



## Configuration: `gangs.yml`

Keys from the default `gangs.yml`, with the comment written above each key. See [Default files](File-gangs-yml.md) for the full file.



| Key                                 | Default                              | What it does                                                                                                                                                                                   |
|-------------------------------------|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name-regex`                        | `"[A-Za-z0-9_]{3,16}"`               |                                                                                                                                                                                                |
| `max-tag-length`                    | `6`                                  |                                                                                                                                                                                                |
| `max-members`                       | `5`                                  |                                                                                                                                                                                                |
| `invite-expire-seconds`             | `120`                                |                                                                                                                                                                                                |
| `top-update-seconds`                | `60`                                 |                                                                                                                                                                                                |
| `rally-seconds`                     | `60`                                 |                                                                                                                                                                                                |
| `friendly-fire`                     | `false`                              |                                                                                                                                                                                                |
| `broadcast-create`                  | `true`                               |                                                                                                                                                                                                |
| `restricted-names`                  | `(section)`                          |                                                                                                                                                                                                |
| `create-cost`                       | `{currency: money, amount: 1000000}` |                                                                                                                                                                                                |
| `levels`                            | `(section)`                          |                                                                                                                                                                                                |
| `levels.max-level`                  | `100`                                |                                                                                                                                                                                                |
| `levels.base-xp`                    | `250`                                |                                                                                                                                                                                                |
| `levels.curve-exponent`             | `1.35`                               |                                                                                                                                                                                                |
| `levels.kill-xp`                    | `25`                                 |                                                                                                                                                                                                |
| `diplomacy`                         | `(section)`                          |                                                                                                                                                                                                |
| `diplomacy.max-allies`              | `3`                                  |                                                                                                                                                                                                |
| `diplomacy.max-rivals`              | `3`                                  |                                                                                                                                                                                                |
| `diplomacy.rival-xp-multiplier`     | `1.5`                                |                                                                                                                                                                                                |
| `bounty`                            | `(section)`                          |                                                                                                                                                                                                |
| `bounty.currency`                   | `money`                              |                                                                                                                                                                                                |
| `bounty.min-amount`                 | `100000`                             |                                                                                                                                                                                                |
| `bounty.claim-cut-percent`          | `25.0`                               |                                                                                                                                                                                                |
| `bounty.claim-xp`                   | `100`                                |                                                                                                                                                                                                |
| `bounty.anti-farm-same-ip`          | `true`                               |                                                                                                                                                                                                |
| `bounty.anti-farm-cooldown-seconds` | `180`                                |                                                                                                                                                                                                |
| `bank`                              | `(section)`                          |                                                                                                                                                                                                |
| `bank.currencies`                   | `[money, tokens, gems]`              |                                                                                                                                                                                                |
| `bank.withdraw-role`                | `LEADER`                             | Which role may withdraw from the bank: MEMBER, OFFICER or LEADER                                                                                                                               |
| `bank.value-per-deposit`            | `(section)`                          | Gang value gained per deposited unit of a currency.                                                                                                                                            |
| `bank.value-per-deposit.gems`       | `1`                                  |                                                                                                                                                                                                |
| `menu`                              | `(section)`                          |                                                                                                                                                                                                |
| `menu.title`                        | `"<dark_gray>Gang » {gang}"`         |                                                                                                                                                                                                |
| `upgrades`                          | `(section)`                          | Upgrades are paid from the gang bank. target "members" adds member slots, any other target (a currency, blocks, xp, procs) adds a multiplier for all members: value is the bonus (0.05 = +5%). |
| `upgrades.members`                  | `(section)`                          |                                                                                                                                                                                                |
| `upgrades.members.display`          | `"<yellow>Member slots"`             |                                                                                                                                                                                                |
| `upgrades.members.icon`             | `PLAYER_HEAD`                        |                                                                                                                                                                                                |
| `upgrades.members.max-level`        | `5`                                  |                                                                                                                                                                                                |
| `upgrades.members.currency`         | `money`                              |                                                                                                                                                                                                |
| `upgrades.members.cost`             | `"5000000 * pow(2, level)"`          |                                                                                                                                                                                                |
| `upgrades.members.target`           | `members`                            |                                                                                                                                                                                                |
| `upgrades.members.value`            | `"level"`                            |                                                                                                                                                                                                |
| `upgrades.tokens`                   | `(section)`                          |                                                                                                                                                                                                |
| `upgrades.tokens.display`           | `"<yellow>Token boost"`              |                                                                                                                                                                                                |
| `upgrades.tokens.icon`              | `SUNFLOWER`                          |                                                                                                                                                                                                |
| `upgrades.tokens.max-level`         | `10`                                 |                                                                                                                                                                                                |
| `upgrades.tokens.currency`          | `tokens`                             |                                                                                                                                                                                                |
| `upgrades.tokens.cost`              | `"250000 * pow(1.8, level)"`         |                                                                                                                                                                                                |
| `upgrades.tokens.target`            | `tokens`                             |                                                                                                                                                                                                |
| `upgrades.tokens.value`             | `"level * 0.05"`                     |                                                                                                                                                                                                |
| `upgrades.money`                    | `(section)`                          |                                                                                                                                                                                                |
| `upgrades.money.display`            | `"<green>Money boost"`               |                                                                                                                                                                                                |
| `upgrades.money.icon`               | `GOLD_INGOT`                         |                                                                                                                                                                                                |
| `upgrades.money.max-level`          | `10`                                 |                                                                                                                                                                                                |
| `upgrades.money.currency`           | `money`                              |                                                                                                                                                                                                |
| `upgrades.money.cost`               | `"10000000 * pow(1.8, level)"`       |                                                                                                                                                                                                |
| `upgrades.money.target`             | `money`                              |                                                                                                                                                                                                |
| `upgrades.money.value`              | `"level * 0.05"`                     |                                                                                                                                                                                                |
| `upgrades.procs`                    | `(section)`                          |                                                                                                                                                                                                |
| `upgrades.procs.display`            | `"<light_purple>Enchant luck"`       |                                                                                                                                                                                                |
| `upgrades.procs.icon`               | `AMETHYST_SHARD`                     |                                                                                                                                                                                                |
| `upgrades.procs.max-level`          | `5`                                  |                                                                                                                                                                                                |
| `upgrades.procs.currency`           | `gems`                               |                                                                                                                                                                                                |
| `upgrades.procs.cost`               | `"5000 * pow(2, level)"`             |                                                                                                                                                                                                |
| `upgrades.procs.target`             | `procs`                              |                                                                                                                                                                                                |
| `upgrades.procs.value`              | `"level * 0.03"`                     |                                                                                                                                                                                                |

---

| [← Previous: Bombs](Bombs.md) | Page 20 of 120 · Modules | [Next: Events →](Events.md) |
|:---|:---:|---:|
