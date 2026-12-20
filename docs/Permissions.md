| [← Previous: Commands](Commands.md) | Page 5 of 120 · General | [Next: Placeholders →](Placeholders.md) |
|:---|:---:|---:|

Permission nodes declared in plugin.yml, plus the ones the code builds from config.

## Main groups

- `appleprison.admin` (default: op) gives every admin permission below as children.
- `appleprison.player` (default: everyone) gives the normal player features.

### Children of appleprison.player

`appleprison.maxrankup``appleprison.maxprestige``appleprison.mine.tp``appleprison.mine.fly``appleprison.gang.create``appleprison.pmine.create``appleprison.autosell``appleprison.casino``appleprison.currency.money.pay``appleprison.currency.tokens.pay``appleprison.currency.gems.pay``appleprison.currency.money.withdraw``appleprison.currency.exchange``appleprison.currency.tokens.withdraw``appleprison.currency.gems.withdraw``appleprison.currency.money.top``appleprison.currency.tokens.top``appleprison.currency.gems.top``appleprison.milestones``appleprison.trade``appleprison.jackpot``appleprison.ascension``appleprison.menu``appleprison.daily.use``appleprison.pickaxe.slot``appleprison.pmines.theme`

### Children of appleprison.admin

`appleprison.admin.reload``appleprison.admin.alerts``appleprison.admin.anticheat``appleprison.admin.setrank``appleprison.admin.setprestige``appleprison.admin.setrebirth``appleprison.admin.pickaxe``appleprison.admin.enchants``appleprison.admin.autominer``appleprison.admin.bombs``appleprison.admin.robots``appleprison.admin.armor``appleprison.admin.gangs``appleprison.admin.events``appleprison.admin.pmines``appleprison.admin.shop``appleprison.admin.pets``appleprison.admin.quests``appleprison.admin.battlepass``appleprison.admin.casino``appleprison.admin.raffle``appleprison.admin.bosses``appleprison.admin.sockets``appleprison.admin.blackmarket``appleprison.admin.vaults``appleprison.admin.mineboss``appleprison.admin.mutations``appleprison.admin.collections``appleprison.collections.others``appleprison.admin.modifiers``appleprison.admin.blacklight``appleprison.currency.admin``appleprison.multiplier.admin``appleprison.mine.admin``appleprison.mine.bypass``appleprison.mine.build``appleprison.history.others``appleprison.pickaxe.drop``appleprison.pickaxe.store``appleprison.admin.tournaments``appleprison.admin.orbs``appleprison.admin.milestones``appleprison.admin.trade``appleprison.admin.ascension``appleprison.admin.menu``appleprison.admin.studio``appleprison.menu.other``appleprison.admin.give``appleprison.admin.season``appleprison.admin.broadcast``appleprison.admin.lint``appleprison.admin.discord``appleprison.admin.history``appleprison.admin.jobs``appleprison.admin.leaderboards``appleprison.admin.prices``appleprison.admin.momentum``appleprison.admin.settings``appleprison.admin.vouchers``appleprison.lostitems.others``appleprison.multiplier.view.others``appleprison.pickaxe.pickup.others``appleprison.enchants.bypass.worlds``appleprison.staff`

## All declared permissions



| Permission                       | Default  | Description                                                                   | Children    |
|----------------------------------|----------|-------------------------------------------------------------------------------|-------------|
| `appleprison.admin`              | op       | All ApplePrison admin permissions.                                            | 64 children |
| `appleprison.player`             | everyone | Default player features.                                                      | 26 children |
| `appleprison.autorankup`         | op       | Auto rank-up toggle.                                                          |             |
| `appleprison.autoprestige`       | op       | Auto prestige toggle.                                                         |             |
| `appleprison.autorebirth`        | op       | Auto rebirth toggle.                                                          |             |
| `appleprison.raffle.bypass`      | op       | Skip the raffle ticket limit.                                                 |             |
| `appleprison.fly.keep`           | op       | Keep flight outside mines after the Fly enchant.                              |             |
| `appleprison.battlepass.premium` | op       | Premium battle pass track.                                                    |             |
| `appleprison.anticheat.bypass`   | nobody   | Never get the anti-macro presence check or the dig limit.                     |             |
| `appleprison.milestones`         | everyone | View Global Block Milestones and Community Goals (/milestones).               |             |
| `appleprison.admin.milestones`   | op       | Manage Global Block Milestones (/milestones add, trigger, reset, reload).     |             |
| `appleprison.trade`              | everyone | Trade items and currencies safely with other players (/trade).                |             |
| `appleprison.jackpot`            | everyone | Enter the high-stakes server-wide Jackpot Arena (/jackpot).                   |             |
| `appleprison.admin.trade`        | op       | Manage Trade and Jackpot Arena settings (/trade reload, /jackpot draw).       |             |
| `appleprison.ascension`          | everyone | Open the Rebirth Ascension Perks & Artifacts shop (/ascension).               |             |
| `appleprison.admin.ascension`    | op       | Manage player Ascension perks and artifacts (/ascension give, reset, reload). |             |
| `appleprison.menu`               | everyone | Open the customizable ApplePrison player hub (/menu).                         |             |
| `appleprison.menu.other`         | op       | Open /menu for another player.                                                |             |
| `appleprison.admin.menu`         | op       | Reload /menu configuration.                                                   |             |



### applecheats.\* nodes

`plugin.yml` also declares 77 `applecheats.*` nodes. The ApplePrison code itself checks `appleprison.admin.anticheat`, `appleprison.admin.alerts` and `appleprison.staff` for the anticheat and staff tools.

Show the 77 applecheats nodes

`applecheats.admin``applecheats.alerts``applecheats.command.help``applecheats.command.alerts``applecheats.command.verbose``applecheats.command.gui``applecheats.command.suspicious``applecheats.command.suspicious.teleport``applecheats.command.info``applecheats.command.history``applecheats.command.checks``applecheats.command.toggle``applecheats.command.reset``applecheats.command.exempt``applecheats.command.debug``applecheats.command.reload``applecheats.bypass``applecheats.bypass.antixray``applecheats.bypass.commands``applecheats.command.perf``applecheats.command.replay``applecheats.bypass.antiesp``applecheats.bypass.antifreecam``applecheats.bypass.creative``applecheats.bypass.operatorpackets``applecheats.command.lag``applecheats.command.ai``applecheats.command.xray``applecheats.gui.ai``applecheats.gui.itemrules``applecheats.gui.laglimiter``applecheats.bypass.itemrules``applecheats.gui.compatibility``applecheats.staff.all``applecheats.report``applecheats.helpop``applecheats.report.nocooldown``applecheats.staff.reports``applecheats.staff.reports.delete``applecheats.staff.helpop``applecheats.staff.warn``applecheats.staff.warnings``applecheats.staff.warnings.remove``applecheats.staff.mute``applecheats.staff.mute.bypass``applecheats.staff.notes``applecheats.staff.seen``applecheats.staff.seen.ip``applecheats.staff.alts``applecheats.staff.restore``applecheats.staff.log``applecheats.staff``applecheats.staff.mode``applecheats.staff.mode.others``applecheats.staff.vanish``applecheats.staff.vanish.others``applecheats.staff.vanish.see``applecheats.staff.freeze``applecheats.staff.inspect``applecheats.staff.inspect.edit``applecheats.staff.inspect.enderchest``applecheats.staff.inspect.containers``applecheats.staff.teleport``applecheats.staff.teleport.here``applecheats.staff.teleport.random``applecheats.staff.teleport.phase``applecheats.staff.chat``applecheats.staff.list``applecheats.staff.admin``applecheats.staff.freeze.bypass``applecheats.command.replays``applecheats.command.packetlog``applecheats.command.printer``applecheats.command.redstone``applecheats.command.network``applecheats.bypass.chat``applecheats.command.web`

## Permissions built from config



| Permission                           | What it does                                                                                                                                                                                                    |
|--------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `appleprison.currency.<id>.pay`      | Use /\<currency\> pay for that currency                                                                                                                                                                         |
| `appleprison.currency.<id>.withdraw` | Withdraw that currency as a note                                                                                                                                                                                |
| `appleprison.currency.<id>.top`      | See the top list for that currency                                                                                                                                                                              |
| `appleprison.enchants.use.<id>`      | Blocks an enchant only when set to false                                                                                                                                                                        |
| `appleprison.enchant.refund`         | Refund when disenchanting                                                                                                                                                                                       |
| `appleprison.vaults.<n>`             | Number of player vaults                                                                                                                                                                                         |
| `appleprison.pmine.block.<material>` | Choose that block for your private mine                                                                                                                                                                         |
| `appleprison.robots.<key>`           | Extra robot slots, as set in robots.yml                                                                                                                                                                         |
| `appleprison.multiplier.<group>`     | Permission multiplier group from multipliers.yml                                                                                                                                                                |
| `appleprison.scoreboard.use`         | Use /scoreboard toggle, on and off                                                                                                                                                                              |
| `appleprison.admin.update`           | /ap update                                                                                                                                                                                                      |
| `appleprison.admin.config`           | /ap config                                                                                                                                                                                                      |
| `per-item permission keys`           | Many configs have a `permission:` key, for example armor sets (`appleprison.armor.golden`), pets (`appleprison.pet.phoenix`), skins (`appleprison.skin.void`) and scoreboards (`appleprison.scoreboard.staff`). |





`appleprison.scoreboard.use`, `appleprison.admin.update` and `appleprison.admin.config` are checked in the code but not declared in `plugin.yml`. Undeclared permissions are op-only by default, so give `appleprison.scoreboard.use` to your player group if players should toggle their scoreboard.

---

| [← Previous: Commands](Commands.md) | Page 5 of 120 · General | [Next: Placeholders →](Placeholders.md) |
|:---|:---:|---:|
