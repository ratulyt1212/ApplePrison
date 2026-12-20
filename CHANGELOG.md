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
