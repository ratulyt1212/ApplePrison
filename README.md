<p align="center">
  <img src="assets/banner.png" alt="ApplePrison" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.1.0-ff4b4b?style=for-the-badge" alt="Version 1.1.0">
  <img src="https://img.shields.io/badge/API-1.4.0-111111?style=for-the-badge" alt="API 1.4.0">
  <img src="https://img.shields.io/badge/Paper%20%26%20Folia-1.21.4%2B-111111?style=for-the-badge" alt="Paper and Folia 1.21.4+">
  <img src="https://img.shields.io/badge/Java-21-111111?style=for-the-badge" alt="Java 21">
</p>

<p align="center">
  <b>The all-in-one prison core for Paper and Folia.</b><br>
  Mines, ranks, prestiges, rebirths, 56 pickaxe enchants, gangs, private mines, pets, robots, a scoreboard<br>
  and 47 modules you can switch on and off, for Java and Bedrock players.
</p>

<p align="center">
  <a href="../../wiki"><b>Wiki</b></a> ·
  <a href="../../wiki/Installation-and-setup"><b>Install</b></a> ·
  <a href="../../wiki/Commands"><b>Commands</b></a> ·
  <a href="../../wiki/Placeholders"><b>Placeholders</b></a> ·
  <a href="../../wiki/Developer-API"><b>Developer API</b></a> ·
  <a href="../../releases"><b>Download</b></a>
</p>

---

## Features

| | |
|---|---|
| ⛏️ **Mining** | Public mines with 3 shapes and 4 reset modes (instant, gradual, regrow, wave), autosell, backpack, autominer, bombs, mine bosses, mutations and powerup orbs. |
| 📈 **Progression** | Ranks A to Z, endless formula prestiges, rebirths, ascension perks, pickaxe levels, battle pass, quests, jobs, daily rewards, collections and server milestones. |
| ✨ **Enchants** | 56 enchants, one file each, with 38 behaviour types. Make a new enchant by copying a file. Ascension levels, loadouts, auto-enchant, skins, crystals and attachments. |
| 💰 **Economy** | Money, tokens, gems and any custom currency. Multipliers with caps and boosters, shop, black market, vouchers, trade, jackpot, provably fair coinflip and raffles. |
| 🏝️ **Private mines** | Void-world plots with size and tier upgrades, tax and entry fees, whitelist and bans, themes and map templates. |
| 👥 **Social** | Gangs with roles, bank, upgrades, allies, rivals and bounties. Leaderboards, tournaments, events and world bosses. |
| 🐾 **Companions** | Pets that give bonuses and mine with you, and robots that break real blocks and earn while you play. |
| 🖥️ **Server tools** | Native Dialog menus for 1.21.6+ clients, chest GUIs, Bedrock forms, scoreboard, anticheat with staff tools, web dashboard, Discord webhooks, in-game config studio and 25 languages. |

Every feature is a module. Turn any of them off in `config.yml`, rename any command in `commands.yml`, and recolour the whole plugin with one `theme:` section.

## Installation

1. Download `ApplePrison-1.1.0.jar` from [Releases](../../releases).
2. Put it in `plugins/` on a Paper or Folia 1.21.4+ server running Java 21, and start the server.
3. Paste your license key into `plugins/ApplePrison/config.yml`. Get it with `/mylicenses` in the AP Development Discord.
4. Restart, then run `/ap lint` to check your setup.

The full guide is on the [wiki](../../wiki/Installation-and-setup).

## Works with

PlaceholderAPI · Vault · LuckPerms · WorldGuard · Geyser and Floodgate · packetevents · ProtocolLib · ItemsAdder · Oraxen · Nexo · PlayerPoints · CoinsEngine · DiscordSRV · LiteBans · ViaVersion

## For developers

```java
ApplePrisonAPI api = ApplePrisonAPI.get();
api.currencies().give(player, "tokens", 500, TransactionCause.API);
```

16 services and 46 Bukkit events. See the [Developer API](../../wiki/Developer-API), [API reference](../../wiki/API-reference) and [Events](../../wiki/Events) pages.

## License

ApplePrison is a paid plugin. This repository holds its documentation, logo and releases. The source code is not public. Each server needs its own license key.

<p align="center"><img src="assets/icon-128.png" width="64" alt=""></p>
