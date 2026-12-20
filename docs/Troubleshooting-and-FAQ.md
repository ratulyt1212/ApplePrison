| [← Previous: Updates and config migration](Updates-and-config-migration.md) | Page 59 of 120 · Guides | [Next: Known issues in 1.1.0 →](Known-issues-in-1-1-0.md) |
|:---|:---:|---:|

Tools that find problems, and answers to common questions.

## Tools



| Command                                    | Does                                                                                  |
|--------------------------------------------|---------------------------------------------------------------------------------------|
| `/ap lint`                                 | Checks every config for mistakes (bad materials, broken formulas, missing references) |
| `/ap health`                               | Health check of the server and modules                                                |
| `/ap modules`                              | Lists modules and their state                                                         |
| `/ap module <id> files`                    | Lists the files of a module                                                           |
| `/ap config get <file> <path>`             | Reads a config value                                                                  |
| `/ap perms [player]`                       | Shows permissions                                                                     |
| `/ap sim <ranks\|prestige> <incomePerHour>` | Simulates how long progression takes                                                  |



## FAQ

### The plugin disables itself on start.

Check `license-key` in `config.yml` and that your host can reach the license server.

### Players can not use /scoreboard.

Give them `appleprison.scoreboard.use`. It is not in `plugin.yml`, so only ops have it by default.

### A command clashes with another plugin.

Rename it in `commands.yml`.

### Bedrock players see chest menus.

Check Floodgate is installed and `bedrock.use-forms: true`.

### Menus look plain.

Turn on the resource pack in `config.yml`.

### Private mines do not load on Folia.

Preload the world `appleprison_pmines`.

### Scoreboard does not show on Folia.

The scoreboard module is idle on Folia.

---

| [← Previous: Updates and config migration](Updates-and-config-migration.md) | Page 59 of 120 · Guides | [Next: Known issues in 1.1.0 →](Known-issues-in-1-1-0.md) |
|:---|:---:|---:|
