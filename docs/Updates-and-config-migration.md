| [← Previous: Customization guides](Customization-guides.md) | Page 58 of 120 · Guides | [Next: Troubleshooting and FAQ →](Troubleshooting-and-FAQ.md) |
|:---|:---:|---:|

How versions, the update checker and automatic config migrations work.

## Version commands

- `/ap version` shows the version, build date, commit and channel (beta if the version has a `-`).
- `/ap changelog [n]` shows the newest changelog entries.
- `/ap update` checks for an update now (`appleprison.admin.update`).

## Update checker

Set under `updates:` in `config.yml`. It reads a JSON file from your `url` every `interval-hours`:



    {
      "stable": {"version": "1.1.0", "url": "https://...", "security": false, "notes": "..."},
      "beta":   {"version": "1.2.0-beta.1", "url": "https://...", "security": false, "notes": "..."}
    }



Admins get a notice on join (`notify-on-join`) and after the plugin was updated (`notify-after-update`).

## Config migrations

- Each config file has a version, stored in `config-versions.yml` in the plugin folder.
- When a newer plugin starts, it upgrades old files step by step. Before changing a file it saves a backup in `backups/config/<date>-v<old>/` and writes what it did to `migration.log`.
- Steps can rename, move or remove keys and change defaults.
- Built in: `privatemines.yml` version 2 adds `kick-location: spawn`.

## Changelog



    # Changelog

    All notable changes to ApplePrison. The format follows Keep a Changelog and versions follow semantic versioning.
    `/ap changelog` shows the newest entries in game.

    ## [1.1.0] - 2026-12-20

    ### Added
    - Public API 1.4.0: modules, configs, messages, player data (with an add-on key/value store), version, private mines, pets, robots, quests, battle pass, selling, bombs, armor, jobs, leaderboards and scoreboard services on `ApplePrisonAPI.get()`.
    - 25 new Bukkit events (ready, reload, module toggle, config change, sell, private mine create/delete/upgrade/enter/setting/access/tax, pet obtain/equip/level/prestige, robot purchase/upgrade/collect, quest complete, job level up, armor purchase/upgrade, battle pass tier, scoreboard show). Most are cancellable and let you change costs and currencies.
    - Sidebar scoreboard (`scoreboard.yml`): boards per world and permission with priorities, animated titles, PlaceholderAPI, hidden score numbers, `/scoreboard` toggle saved per player.
    - Private mines: create permission, name and MOTD length limits, whitelist and ban list limits, kick location, separate entry-fee and tax currencies, world border options, per-upgrade currency, permission and commands, and commands on create and upgrade.
    - Config versions and automatic migrations with backups in `backups/config/` and a `migration.log`.
    - Version system: `/ap version` shows build details, `/ap changelog`, `/ap update` with an optional update checker (`updates:` in config.yml) and admin notices after an update.
    - `/ap module <id> <on|off|reload|files>` and `/ap config <get|set|reload> <file> [path] [value]`.

    ### Changed
    - Messages that were written in code are now in `messages.yml`.

    ## [1.0.0]

    ### Added
    - First release.

---

| [← Previous: Customization guides](Customization-guides.md) | Page 58 of 120 · Guides | [Next: Troubleshooting and FAQ →](Troubleshooting-and-FAQ.md) |
|:---|:---:|---:|
