| [← Previous: Troubleshooting and FAQ](Troubleshooting-and-FAQ.md) | Page 60 of 120 · Guides | [Next: Developer API →](Developer-API.md) |
|:---|:---:|---:|

Things found while writing this wiki from the code. Worth fixing in the next version.

- `appleprison.scoreboard.use`, `appleprison.admin.update` and `appleprison.admin.config` are used in the code but not declared in `plugin.yml`, and are not children of `appleprison.admin`.
- `plugin.yml` declares about 80 `applecheats.*` nodes that no ApplePrison code checks.
- In `quests.yml`, the `daily_boss` reward runs `bomb give {player} medium 1`, but `bombs.yml` has only small, large and apple bombs.
- `config.yml` says languages are "en, de, es, fr, pt_br", but `lang/` ships 25 languages.
- The Jobs code comment shows `MINE_BLOCK:diamond_ore`, while `jobs.yml` uses `MINE_BLOCK|diamond_ore`.
- `config.yml` has no `number-format.suffixes` key, though the code reads one. `bedrock.yml` is reloaded by the code but is not in the default files.

---

| [← Previous: Troubleshooting and FAQ](Troubleshooting-and-FAQ.md) | Page 60 of 120 · Guides | [Next: Developer API →](Developer-API.md) |
|:---|:---:|---:|
