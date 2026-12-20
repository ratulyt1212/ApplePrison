| [← Previous: Main config (config.yml)](Main-config-config-yml.md) | Page 4 of 120 · General | [Next: Permissions →](Permissions.md) |
|:---|:---:|---:|

Every command and sub-command, read from the code, with the permission it checks.

Commands are not in `plugin.yml`. They are registered at runtime from `commands.yml`, where every command has a key. Rename a command, change its aliases, add a permission or switch it off:



    # commands.yml
    mine: {name: mine, aliases: [mines, warp-mines]}
    gang:
      name: clan
      aliases: [c]
      permission: myserver.clans    # optional: needed to use the command at all
      enabled: true



Run `/ap reload` after a change. Players may need to rejoin for tab completion. The tables below use the default names.

## All main commands



| commands.yml key  | Command           | Aliases                            |
|-------------------|-------------------|------------------------------------|
| `admin`           | `/appleprison`    | /ap, /aprison                      |
| `currency-money`  | `/money`          | /bal, /balance, /eco               |
| `currency-tokens` | `/tokens`         | /token, /t                         |
| `currency-gems`   | `/gems`           | /gem                               |
| `currencies`      | `/currencies`     | /currency, /exchange, /wallet      |
| `multiplier`      | `/multiplier`     | /multi, /boosters                  |
| `history`         | `/history`        | /transactions                      |
| `mine`            | `/mine`           | /mines, /warp-mines                |
| `rankup`          | `/rankup`         | /ru                                |
| `maxrankup`       | `/maxrankup`      | /rankupmax, /mru                   |
| `autorankup`      | `/autorankup`     | /aru                               |
| `ranks`           | `/ranks`          |                                    |
| `progression`     | `/progression`    | /prog                              |
| `setrank`         | `/setrank`        |                                    |
| `prestige`        | `/prestige`       | /p                                 |
| `prestiges`       | `/prestiges`      |                                    |
| `maxprestige`     | `/maxprestige`    | /prestigemax, /mp                  |
| `autoprestige`    | `/autoprestige`   | /autp                              |
| `prestigetop`     | `/prestigetop`    | /ptop                              |
| `setprestige`     | `/setprestige`    |                                    |
| `rebirth`         | `/rebirth`        | /rb                                |
| `rebirths`        | `/rebirths`       |                                    |
| `setrebirth`      | `/setrebirth`     |                                    |
| `pickaxe`         | `/pickaxe`        | /pick                              |
| `skins`           | `/skins`          | /pickaxeskins                      |
| `enchant`         | `/enchant`        | /enchants, /upgrade, /e            |
| `disenchant`      | `/disenchant`     | /de                                |
| `enchanttoggle`   | `/enchanttoggle`  | /etoggle, /toggles                 |
| `enchantadmin`    | `/enchantadmin`   | /eadmin                            |
| `sellall`         | `/sellall`        | /sell                              |
| `autosell`        | `/autosell`       | /as                                |
| `backpack`        | `/backpack`       | /bp                                |
| `sellprices`      | `/sellprices`     | /prices                            |
| `autominer`       | `/autominer`      | /am                                |
| `bomb`            | `/bomb`           | /bombs                             |
| `gang`            | `/gang`           | /g, /gangs                         |
| `events`          | `/events`         | /boosts                            |
| `robots`          | `/robots`         | /robot, /minions, /minion          |
| `armor`           | `/prisonarmor`    | /parmor                            |
| `privatemine`     | `/pmine`          | /privatemine, /pm                  |
| `quests`          | `/quests`         | /quest, /missions                  |
| `shop`            | `/shop`           | /store                             |
| `pets`            | `/pets`           | /pet                               |
| `top`             | `/top`            | /leaderboard, /baltop              |
| `lostitems`       | `/lostitems`      | /lost                              |
| `language`        | `/language`       | /lang                              |
| `battlepass`      | `/pass`           | /battlepass, /season               |
| `daily`           | `/daily`          | /reward, /rewards                  |
| `scoreboard`      | `/scoreboard`     | /sb, /board                        |
| `coinflip`        | `/coinflip`       | /cf                                |
| `casino`          | `/casino`         | /gamble                            |
| `raffle`          | `/raffle`         | /lottery                           |
| `boss`            | `/boss`           | /bosses                            |
| `sockets`         | `/sockets`        | /crystals, /attachments            |
| `blackmarket`     | `/blackmarket`    | /bm                                |
| `vaults`          | `/pv`             | /vault, /playervault               |
| `momentum`        | `/momentum`       | /mom                               |
| `mineboss`        | `/mineboss`       | /mboss, /mb                        |
| `mutations`       | `/mutations`      | /mutation, /mutate                 |
| `collections`     | `/collections`    | /collection, /album                |
| `modifiers`       | `/modifiers`      | /modifier, /today, /daily-modifier |
| `blacklight`      | `/blacklight`     | /bl, /blackout                     |
| `enchantloadout`  | `/enchantloadout` | /eloadout, /loadout, /loadouts     |
| `autoenchant`     | `/autoenchant`    | /aenchant, /ae                     |
| `tournament`      | `/tournament`     | /tourney, /tournaments             |
| `orbs`            | `/orbs`           | /poweruporbs, /orb                 |
| `milestones`      | `/milestones`     | /milestone, /goals, /community     |
| `trade`           | `/trade`          | /trades                            |
| `jackpot`         | `/jackpot`        | /jp                                |
| `ascension`       | `/ascension`      | /ascend, /perks, /artifacts        |
| `menu`            | `/menu`           | /hub, /prison, /menus              |
| `studio`          | `/studio`         | /editor, /serverstudio, /apstudio  |
| `settings`        | `/settings`       | /setting, /prefs, /preferences     |
| `stats`           | `/stats`          | /miningstats                       |
| `mininghud`       | `/mininghud`      | /hud                               |
| `virtualbreak`    | `/virtualbreak`   | /vbreak                            |
| `value`           | `/value`          | /pickaxevalue                      |
| `voucher`         | `/voucher`        | /vouchers                          |
| `jobs`            | `/jobs`           | /job                               |
| `gangchat`        | `/gc`             | /gangchat                          |
| `allychat`        | `/allychat`       | /achat                             |
| `paytoggle`       | `/paytoggle`      |                                    |
| `payon`           | `/payon`          |                                    |
| `payoff`          | `/payoff`         |                                    |
| `discord`         | `/discord`        | /dc                                |
| `apac`            | `/apac`           | /ac, /prisonac, /anticheat         |
| `verify`          | `/verify`         | /captcha                           |
| `staff`           | `/staff`          | /staffmode                         |
| `vanish`          | `/vanish`         | /v                                 |
| `freeze`          | `/freeze`         | /ss                                |
| `inspect`         | `/inspect`        | /invsee                            |
| `staffchat`       | `/sc`             | /staffchat                         |
| `report`          | `/report`         |                                    |



## Sub-commands by area

### Admin (/appleprison)



| Command                                                      | Aliases       | Permission                    | Notes                                       |
|--------------------------------------------------------------|---------------|-------------------------------|---------------------------------------------|
| `/appleprison`                                               | /ap, /aprison | \-                            | Main command (commands.yml key `admin`)     |
| `/appleprison give <player> <item> [amount]`                 |               | `appleprison.admin.give`      |                                             |
| `/appleprison lint`                                          |               | `appleprison.admin`           |                                             |
| `/appleprison season reset <kind,kind,...>`                  |               | `appleprison.admin.season`    |                                             |
| `/appleprison reload [module]`                               |               | `appleprison.admin.reload`    |                                             |
| `/appleprison bc <message>`                                  |               | `appleprison.admin.broadcast` | alias: broadcast                            |
| `/appleprison health`                                        |               | `appleprison.admin.lint`      | alias: health-check                         |
| `/appleprison player <player>`                               |               | `appleprison.admin`           |                                             |
| `/appleprison perms [player]`                                |               | `appleprison.admin`           |                                             |
| `/appleprison sim <ranks\|prestige> <incomePerHour>`          |               | `appleprison.admin`           |                                             |
| `/appleprison version`                                       |               | `appleprison.admin`           |                                             |
| `/appleprison changelog`                                     |               | `appleprison.admin`           |                                             |
| `/appleprison update`                                        |               | `appleprison.admin.update`    |                                             |
| `/appleprison module <id> <on\|off\|reload\|files>`             |               | `appleprison.admin.reload`    |                                             |
| `/appleprison config <get\|set\|reload> <file> [path] [value]` |               | `appleprison.admin.config`    |                                             |
| `/appleprison save`                                          |               | `appleprison.admin`           |                                             |
| `/appleprison modules`                                       |               | `appleprison.admin`           | players only                                |
| `/appleprison admin`                                         |               | `appleprison.admin`           | players only                                |
| `/appleprison players [player]`                              |               | `appleprison.admin`           | players only                                |
| `/appleprison configs`                                       |               | `appleprison.admin`           | players only                                |
| `/appleprison theme`                                         |               | `appleprison.admin`           | players only                                |
| `/appleprison menueditor`                                    |               | `appleprison.admin`           | players only                                |
| `/appleprison studio`                                        |               | `appleprison.admin.studio`    | players only                                |
| `/appleprison langs`                                         |               | `appleprison.admin`           | players only                                |
| `/appleprison lang [language]`                               |               | \-                            | alias: language                             |
| `/appleprison lostitems [player]`                            |               | \-                            | alias: lost                                 |
| `/lostitems`                                                 | /lost         | \-                            | Main command (commands.yml key `lostitems`) |
| `/language`                                                  | /lang         | \-                            | Main command (commands.yml key `language`)  |



### Currencies



| Command                                           | Aliases                       | Permission                      | Notes                                                 |
|---------------------------------------------------|-------------------------------|---------------------------------|-------------------------------------------------------|
| `/currencies`                                     | /currency, /exchange, /wallet | \-                              | Main command (commands.yml key `currencies`)          |
| `/currencies exchange <pair> <amount>`            |                               | `appleprison.currency.exchange` | players only                                          |
| `/currencies reload`                              |                               | `appleprison.currency.admin`    |                                                       |
| `/paytoggle`                                      |                               | \-                              | Main command (commands.yml key `paytoggle`)           |
| `/payon`                                          |                               | \-                              | Main command (commands.yml key `payon`)               |
| `/payoff`                                         |                               | \-                              | Main command (commands.yml key `payoff`)              |
| `/c.commandName()`                                |                               | \-                              | Main command (commands.yml key `currency-" + c.id()`) |
| `/c.commandName() pay <player> <amount>`          |                               | `perm + ".pay"`                 | players only                                          |
| `/c.commandName() withdraw <amount> [count]`      |                               | `perm + ".withdraw"`            | players only                                          |
| `/c.commandName() give <player> <amount>`         |                               | `appleprison.currency.admin`    |                                                       |
| `/c.commandName() take <player> <amount>`         |                               | `appleprison.currency.admin`    |                                                       |
| `/c.commandName() set <player> <amount>`          |                               | `appleprison.currency.admin`    |                                                       |
| `/c.commandName() addrandom <player> <min> <max>` |                               | `appleprison.currency.admin`    |                                                       |
| `/c.commandName() top`                            |                               | `perm + ".top"`                 |                                                       |



### Multipliers



| Command                                                                       | Aliases           | Permission                           | Notes                                        |
|-------------------------------------------------------------------------------|-------------------|--------------------------------------|----------------------------------------------|
| `/multiplier`                                                                 | /multi, /boosters | \-                                   | Main command (commands.yml key `multiplier`) |
| `/multiplier reload`                                                          |                   | `appleprison.multiplier.admin`       |                                              |
| `/multiplier view <player>`                                                   |                   | `appleprison.multiplier.view.others` |                                              |
| `/multiplier give <player> <target> <multiplier> <time>`                      |                   | `appleprison.multiplier.admin`       |                                              |
| `/multiplier global <target> <multiplier> <time>`                             |                   | `appleprison.multiplier.admin`       |                                              |
| `/multiplier booster <player> <target> <multiplier> <time> [amount] [factor]` |                   | `appleprison.multiplier.admin`       |                                              |
| `/multiplier stopglobal <target\|all>`                                         |                   | `appleprison.multiplier.admin`       |                                              |
| `/multiplier remove <player> <target\|all>`                                    |                   | `appleprison.multiplier.admin`       |                                              |
| `/multiplier clear <player\|global>`                                           |                   | `appleprison.multiplier.admin`       |                                              |



### History



| Command           | Aliases       | Permission                  | Notes                                     |
|-------------------|---------------|-----------------------------|-------------------------------------------|
| `/history`        | /transactions | \-                          | Main command (commands.yml key `history`) |
| `/history reload` |               | `appleprison.admin.history` |                                           |



### Mines



| Command                                              | Aliases             | Permission               | Notes                                  |
|------------------------------------------------------|---------------------|--------------------------|----------------------------------------|
| `/mine`                                              | /mines, /warp-mines | \-                       | Main command (commands.yml key `mine`) |
| `/mine wand`                                         |                     | `appleprison.mine.admin` | players only                           |
| `/mine pos1`                                         |                     | `appleprison.mine.admin` | players only                           |
| `/mine pos2`                                         |                     | `appleprison.mine.admin` | players only                           |
| `/mine wizard`                                       |                     | `appleprison.mine.admin` | players only                           |
| `/mine create <name>`                                |                     | `appleprison.mine.admin` | players only                           |
| `/mine redefine <mine>`                              |                     | `appleprison.mine.admin` | players only                           |
| `/mine delete <mine>`                                |                     | `appleprison.mine.admin` |                                        |
| `/mine list`                                         |                     | `appleprison.mine.admin` |                                        |
| `/mine reload`                                       |                     | `appleprison.mine.admin` |                                        |
| `/mine info <mine>`                                  |                     | `appleprison.mine.admin` |                                        |
| `/mine clone <source> <new>`                         |                     | `appleprison.mine.admin` | players only                           |
| `/mine tp <mine>`                                    |                     | `appleprison.mine.tp`    | players only                           |
| `/mine reset <mine\|all>`                             |                     | `appleprison.mine.admin` |                                        |
| `/mine setspawn <mine>`                              |                     | `appleprison.mine.admin` | players only                           |
| `/mine hologram <mine> [remove]`                     |                     | `appleprison.mine.admin` | players only                           |
| `/mine addblock <mine> <material> <weight>`          |                     | `appleprison.mine.admin` |                                        |
| `/mine removeblock <mine> <material>`                |                     | `appleprison.mine.admin` |                                        |
| `/mine setprice <mine> <material> <price>`           |                     | `appleprison.mine.admin` |                                        |
| `/mine settimer <mine> <seconds>`                    |                     | `appleprison.mine.admin` |                                        |
| `/mine setpercent <mine> <percent>`                  |                     | `appleprison.mine.admin` |                                        |
| `/mine setpacket <mine> <true\|false>`                |                     | `appleprison.mine.admin` |                                        |
| `/mine setmode <mine> <INSTANT\|GRADUAL\|REGROW\|WAVE>` |                     | `appleprison.mine.admin` |                                        |
| `/mine setshape <mine> <CUBOID\|SPHERE\|CYLINDER>`     |                     | `appleprison.mine.admin` |                                        |
| `/mine setpermission <mine> <permission\|none>`       |                     | `appleprison.mine.admin` |                                        |
| `/mine setrank <mine> <rank\|none>`                   |                     | `appleprison.mine.admin` |                                        |
| `/mine setprestige <mine> <prestige>`                |                     | `appleprison.mine.admin` |                                        |
| `/mine rename <mine> <display name...>`              |                     | `appleprison.mine.admin` |                                        |
| `/mine fly <mine> <true\|false>`                      |                     | `appleprison.mine.admin` |                                        |
| `/mine effect <mine> <effect\|clear> [amplifier]`     |                     | `appleprison.mine.admin` |                                        |
| `/mine prices <mine>`                                |                     | `appleprison.mine.admin` | players only                           |
| `/mine import <name> <worldguard-region>`            |                     | `appleprison.mine.admin` | players only                           |
| `/mine panel <mine>`                                 |                     | `appleprison.mine.admin` | players only                           |



### Ranks, prestiges, rebirths



| Command          | Aliases           | Permission                      | Notes                                          |
|------------------|-------------------|---------------------------------|------------------------------------------------|
| `/rankup`        | /ru               | \-                              | Main command (commands.yml key `rankup`)       |
| `/maxrankup`     | /rankupmax, /mru  | `appleprison.maxrankup`         | Main command (commands.yml key `maxrankup`)    |
| `/autorankup`    | /aru              | \-                              | Main command (commands.yml key `autorankup`)   |
| `/ranks`         |                   | \-                              | Main command (commands.yml key `ranks`)        |
| `/progression`   | /prog             | \-                              | Main command (commands.yml key `progression`)  |
| `/setrank`       |                   | `appleprison.admin.setrank`     | Main command (commands.yml key `setrank`)      |
| `/prestige`      | /p                | \-                              | Main command (commands.yml key `prestige`)     |
| `/prestige menu` |                   | \-                              | players only                                   |
| `/prestiges`     |                   | \-                              | Main command (commands.yml key `prestiges`)    |
| `/maxprestige`   | /prestigemax, /mp | `appleprison.maxprestige`       | Main command (commands.yml key `maxprestige`)  |
| `/autoprestige`  | /autp             | \-                              | Main command (commands.yml key `autoprestige`) |
| `/prestigetop`   | /ptop             | \-                              | Main command (commands.yml key `prestigetop`)  |
| `/setprestige`   |                   | `appleprison.admin.setprestige` | Main command (commands.yml key `setprestige`)  |
| `/rebirth`       | /rb               | \-                              | Main command (commands.yml key `rebirth`)      |
| `/rebirth menu`  |                   | \-                              | players only                                   |
| `/rebirth auto`  |                   | `appleprison.autorebirth`       | players only                                   |
| `/rebirth info`  |                   | \-                              | players only                                   |
| `/rebirths`      |                   | \-                              | Main command (commands.yml key `rebirths`)     |
| `/setrebirth`    |                   | `appleprison.admin.setrebirth`  | Main command (commands.yml key `setrebirth`)   |



### Pickaxe and skins



| Command                                   | Aliases       | Permission                  | Notes                                     |
|-------------------------------------------|---------------|-----------------------------|-------------------------------------------|
| `/skins`                                  | /pickaxeskins | \-                          | Main command (commands.yml key `skins`)   |
| `/pickaxe`                                | /pick         | \-                          | Main command (commands.yml key `pickaxe`) |
| `/pickaxe reload`                         |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe give <player>`                  |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe create <player> [material]`     |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe convert`                        |               | `appleprison.admin.pickaxe` | players only                              |
| `/pickaxe setlevel <player> <level>`      |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe addxp <player> <amount>`        |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe setxp <player> <amount>`        |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe unsoulbind`                     |               | `appleprison.admin.pickaxe` | players only                              |
| `/pickaxe slot <1-9\|off>`                 |               | `appleprison.pickaxe.slot`  | players only                              |
| `/pickaxe clear <player> [keep-starting]` |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe skin <player> <skin>`           |               | `appleprison.admin.pickaxe` |                                           |
| `/pickaxe setskin <player> <skin\|none>`   |               | `appleprison.admin.pickaxe` |                                           |



### Enchants



| Command                                                | Aliases                        | Permission                   | Notes                                            |
|--------------------------------------------------------|--------------------------------|------------------------------|--------------------------------------------------|
| `/enchant`                                             | /enchants, /upgrade, /e        | \-                           | Main command (commands.yml key `enchant`)        |
| `/disenchant`                                          | /de                            | \-                           | Main command (commands.yml key `disenchant`)     |
| `/value`                                               | /pickaxevalue                  | \-                           | Main command (commands.yml key `value`)          |
| `/enchanttoggle`                                       | /etoggle, /toggles             | \-                           | Main command (commands.yml key `enchanttoggle`)  |
| `/enchantadmin`                                        | /eadmin                        | `appleprison.admin.enchants` | Main command (commands.yml key `enchantadmin`)   |
| `/enchantadmin gui [player]`                           |                                | `appleprison.admin.enchants` | players only                                     |
| `/enchantadmin set <player> <enchant\|all> <level\|max>` |                                | `appleprison.admin.enchants` |                                                  |
| `/enchantadmin ascend <player> <enchant> <ascension>`  |                                | `appleprison.admin.enchants` |                                                  |
| `/enchantadmin list`                                   |                                | `appleprison.admin.enchants` |                                                  |
| `/enchantadmin test <enchant\|all> [level]`             |                                | `appleprison.admin.enchants` | players only                                     |
| `/enchantloadout`                                      | /eloadout, /loadout, /loadouts | \-                           | Main command (commands.yml key `enchantloadout`) |
| `/enchantloadout save <name>`                          |                                | \-                           | players only                                     |
| `/enchantloadout apply <name>`                         |                                | \-                           | players only                                     |
| `/enchantloadout delete <name>`                        |                                | \-                           | players only                                     |
| `/autoenchant`                                         | /aenchant, /ae                 | \-                           | Main command (commands.yml key `autoenchant`)    |



### Mining, selling, backpack



| Command                                  | Aliases      | Permission                 | Notes                                          |
|------------------------------------------|--------------|----------------------------|------------------------------------------------|
| `/stats`                                 | /miningstats | \-                         | Main command (commands.yml key `stats`)        |
| `/mininghud`                             | /hud         | \-                         | Main command (commands.yml key `mininghud`)    |
| `/virtualbreak`                          | /vbreak      | \-                         | Main command (commands.yml key `virtualbreak`) |
| `/virtualbreak exclude <enchant>`        |              | \-                         | players only                                   |
| `/sellall`                               | /sell        | \-                         | Main command (commands.yml key `sellall`)      |
| `/autosell`                              | /as          | \-                         | Main command (commands.yml key `autosell`)     |
| `/backpack`                              | /bp          | \-                         | Main command (commands.yml key `backpack`)     |
| `/sellprices`                            | /prices      | \-                         | Main command (commands.yml key `sellprices`)   |
| `/sellprices edit`                       |              | `appleprison.admin.prices` | players only                                   |
| `/sellprices region <worldguard-region>` |              | `appleprison.admin.prices` | players only                                   |



### AntiCheat and staff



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



### Autominer



| Command                                       | Aliases | Permission                    | Notes                                       |
|-----------------------------------------------|---------|-------------------------------|---------------------------------------------|
| `/autominer`                                  | /am     | \-                            | Main command (commands.yml key `autominer`) |
| `/autominer toggle`                           |         | \-                            | players only                                |
| `/autominer status`                           |         | \-                            | players only                                |
| `/autominer regions`                          |         | `appleprison.admin.autominer` |                                             |
| `/autominer reload`                           |         | `appleprison.admin.autominer` |                                             |
| `/autominer give <player> <time>`             |         | `appleprison.admin.autominer` |                                             |
| `/autominer resetstats <player>`              |         | `appleprison.admin.autominer` |                                             |
| `/autominer voucher <player> <time> [amount]` |         | `appleprison.admin.autominer` |                                             |
| `/autominer setregion <name>`                 |         | `appleprison.admin.autominer` | players only                                |
| `/autominer setteleport`                      |         | `appleprison.admin.autominer` | players only                                |
| `/autominer delregion <name>`                 |         | `appleprison.admin.autominer` |                                             |



### Bombs



| Command                               | Aliases | Permission                | Notes                                  |
|---------------------------------------|---------|---------------------------|----------------------------------------|
| `/bomb`                               | /bombs  | \-                        | Main command (commands.yml key `bomb`) |
| `/bomb shop`                          |         | \-                        | players only                           |
| `/bomb give <player> <type> [amount]` |         | `appleprison.admin.bombs` |                                        |
| `/bomb list`                          |         | `appleprison.admin.bombs` |                                        |
| `/bomb reload`                        |         | `appleprison.admin.bombs` |                                        |



### Gangs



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



### Events



| Command                            | Aliases | Permission                 | Notes                                    |
|------------------------------------|---------|----------------------------|------------------------------------------|
| `/events`                          | /boosts | \-                         | Main command (commands.yml key `events`) |
| `/events list`                     |         | \-                         |                                          |
| `/events reload`                   |         | `appleprison.admin.events` |                                          |
| `/events start <event> [duration]` |         | `appleprison.admin.events` |                                          |
| `/events stop <event\|all>`         |         | `appleprison.admin.events` |                                          |



### Robots



| Command                                               | Aliases                   | Permission                 | Notes                                    |
|-------------------------------------------------------|---------------------------|----------------------------|------------------------------------------|
| `/robots`                                             | /robot, /minions, /minion | \-                         | Main command (commands.yml key `robots`) |
| `/robots collect`                                     |                           | \-                         | players only                             |
| `/robots shop`                                        |                           | \-                         | players only                             |
| `/robots food`                                        |                           | \-                         | players only                             |
| `/robots givefood <player> <food> [amount]`           |                           | `appleprison.admin.robots` |                                          |
| `/robots give <player> <tier> [amount]`               |                           | `appleprison.admin.robots` |                                          |
| `/robots givegenerator <player> <generator> [amount]` |                           | `appleprison.admin.robots` |                                          |
| `/robots open <player>`                               |                           | `appleprison.admin.robots` | players only                             |
| `/robots listtypes`                                   |                           | `appleprison.admin.robots` |                                          |
| `/robots reload`                                      |                           | `appleprison.admin.robots` |                                          |



### Armor



| Command                                                     | Aliases | Permission                | Notes                                   |
|-------------------------------------------------------------|---------|---------------------------|-----------------------------------------|
| `/prisonarmor`                                              | /parmor | \-                        | Main command (commands.yml key `armor`) |
| `/prisonarmor list`                                         |         | \-                        |                                         |
| `/prisonarmor preview <set>`                                |         | \-                        | players only                            |
| `/prisonarmor give <player> <set> [piece\|all]`              |         | `appleprison.admin.armor` |                                         |
| `/prisonarmor givelevel <player> <set> <piece\|all> <level>` |         | `appleprison.admin.armor` |                                         |
| `/prisonarmor setlevel <player> <set> <piece\|all> <level>`  |         | `appleprison.admin.armor` |                                         |
| `/prisonarmor reload`                                       |         | `appleprison.admin.armor` |                                         |



### Private mines



| Command                                                                                        | Aliases           | Permission                 | Notes                                         |
|------------------------------------------------------------------------------------------------|-------------------|----------------------------|-----------------------------------------------|
| `/pmine`                                                                                       | /privatemine, /pm | \-                         | Main command (commands.yml key `privatemine`) |
| `/pmine create`                                                                                |                   | \-                         | players only                                  |
| `/pmine go [player]`                                                                           |                   | \-                         | players only                                  |
| `/pmine list`                                                                                  |                   | \-                         | players only                                  |
| `/pmine top [tier\|size\|tax\|fee]`                                                               |                   | \-                         | players only                                  |
| `/pmine upgrade`                                                                               |                   | \-                         | players only                                  |
| `/pmine expand`                                                                                |                   | \-                         | players only                                  |
| `/pmine block [clear]`                                                                         |                   | \-                         | players only                                  |
| `/pmine open`                                                                                  |                   | \-                         | players only                                  |
| `/pmine close`                                                                                 |                   | \-                         | players only                                  |
| `/pmine tax <percent>`                                                                         |                   | \-                         | players only                                  |
| `/pmine entryfee <amount>`                                                                     |                   | \-                         | players only                                  |
| `/pmine claim`                                                                                 |                   | \-                         | players only                                  |
| `/pmine resetpercent <20-95>`                                                                  |                   | \-                         | players only                                  |
| `/pmine setname <name\|clear>`                                                                  |                   | \-                         | players only                                  |
| `/pmine setmotd <motd\|clear>`                                                                  |                   | \-                         | players only                                  |
| `/pmine add <player>`                                                                          |                   | \-                         | players only                                  |
| `/pmine remove <player>`                                                                       |                   | \-                         | players only                                  |
| `/pmine ban <player>`                                                                          |                   | \-                         | players only                                  |
| `/pmine unban <player>`                                                                        |                   | \-                         | players only                                  |
| `/pmine kick <player>`                                                                         |                   | \-                         | players only                                  |
| `/pmine reset`                                                                                 |                   | \-                         | players only                                  |
| `/pmine theme <theme>`                                                                         |                   | `appleprison.pmines.theme` | players only                                  |
| `/pmine delete <player>`                                                                       |                   | `appleprison.admin.pmines` |                                               |
| `/pmine reload`                                                                                |                   | `appleprison.admin.pmines` |                                               |
| `/pmine admin <maps\|wand\|create\|edit\|place\|deletemap\|setdefault\|setmap\|exit\|forcecreate\|force` |                   | `appleprison.admin.pmines` |                                               |
| `/pmine map [map]`                                                                             |                   | \-                         | players only                                  |



### Quests



| Command                                                           | Aliases           | Permission                 | Notes                                    |
|-------------------------------------------------------------------|-------------------|----------------------------|------------------------------------------|
| `/quests`                                                         | /quest, /missions | \-                         | Main command (commands.yml key `quests`) |
| `/quests claim`                                                   |                   | \-                         | players only                             |
| `/quests reload`                                                  |                   | `appleprison.admin.quests` |                                          |
| `/quests reset <player> [quest\|all]`                              |                   | `appleprison.admin.quests` |                                          |
| `/quests complete <player> <quest>`                               |                   | `appleprison.admin.quests` |                                          |
| `/quests progress <player> <quest> <amount>`                      |                   | `appleprison.admin.quests` |                                          |
| `/quests create <id> <type> <amount> [DAILY\|WEEKLY\|MONTHLY\|ONCE]` |                   | `appleprison.admin.quests` |                                          |



### Jobs



| Command                            | Aliases | Permission               | Notes                                  |
|------------------------------------|---------|--------------------------|----------------------------------------|
| `/jobs`                            | /job    | \-                       | Main command (commands.yml key `jobs`) |
| `/jobs join <job>`                 |         | \-                       | players only                           |
| `/jobs leave <job>`                |         | \-                       | players only                           |
| `/jobs xp <player> <job> <amount>` |         | `appleprison.admin.jobs` |                                        |
| `/jobs reset <player> <job\|all>`   |         | `appleprison.admin.jobs` |                                        |
| `/jobs reload`                     |         | `appleprison.admin.jobs` |                                        |



### Shop



| Command                                               | Aliases | Permission               | Notes                                  |
|-------------------------------------------------------|---------|--------------------------|----------------------------------------|
| `/shop`                                               | /store  | \-                       | Main command (commands.yml key `shop`) |
| `/shop reload`                                        |         | `appleprison.admin.shop` |                                        |
| `/shop setprice <category> <item> <price> [currency]` |         | `appleprison.admin.shop` |                                        |



### Pets



| Command                                | Aliases | Permission               | Notes                                  |
|----------------------------------------|---------|--------------------------|----------------------------------------|
| `/pets`                                | /pet    | \-                       | Main command (commands.yml key `pets`) |
| `/pets companion`                      |         | \-                       | players only                           |
| `/pets give <player> <pet> [rarity]`   |         | `appleprison.admin.pets` |                                        |
| `/pets egg <player> [rarity] [amount]` |         | `appleprison.admin.pets` |                                        |
| `/pets reload`                         |         | `appleprison.admin.pets` |                                        |



### Battle pass



| Command                               | Aliases              | Permission                     | Notes                                        |
|---------------------------------------|----------------------|--------------------------------|----------------------------------------------|
| `/pass`                               | /battlepass, /season | \-                             | Main command (commands.yml key `battlepass`) |
| `/pass xp <player> <amount>`          |                      | `appleprison.admin.battlepass` |                                              |
| `/pass premium <player> [true\|false]` |                      | `appleprison.admin.battlepass` |                                              |



### Daily rewards



| Command  | Aliases           | Permission              | Notes                                   |
|----------|-------------------|-------------------------|-----------------------------------------|
| `/daily` | /reward, /rewards | `appleprison.daily.use` | Main command (commands.yml key `daily`) |



### Casino and raffle



| Command                                   | Aliases  | Permission                 | Notes                                      |
|-------------------------------------------|----------|----------------------------|--------------------------------------------|
| `/coinflip`                               | /cf      | \-                         | Main command (commands.yml key `coinflip`) |
| `/coinflip create <currency> <amount>`    |          | `appleprison.casino`       | players only                               |
| `/coinflip cancel`                        |          | `appleprison.casino`       | players only                               |
| `/coinflip join <player>`                 |          | `appleprison.casino`       | players only                               |
| `/coinflip seed [seed]`                   |          | `appleprison.casino`       | players only                               |
| `/coinflip fair`                          |          | `appleprison.casino`       | players only                               |
| `/coinflip verify <id>`                   |          | `appleprison.casino`       |                                            |
| `/coinflip stats [player]`                |          | `appleprison.casino`       |                                            |
| `/coinflip top <currency>`                |          | `appleprison.casino`       |                                            |
| `/coinflip excludeself <currency> <days>` |          | `appleprison.casino`       | players only                               |
| `/coinflip excludeselfpermanent`          |          | `appleprison.casino`       | players only                               |
| `/coinflip exclude <currency\|all> [days]` |          | `appleprison.casino`       | players only                               |
| `/coinflip unexclude <player>`            |          | `appleprison.admin.casino` |                                            |
| `/coinflip reload`                        |          | `appleprison.admin.casino` |                                            |
| `/casino`                                 | /gamble  | \-                         | Main command (commands.yml key `casino`)   |
| `/casino reload`                          |          | `appleprison.admin.casino` |                                            |
| `/raffle`                                 | /lottery | \-                         | Main command (commands.yml key `raffle`)   |
| `/raffle buy <amount>`                    |          | \-                         | players only                               |
| `/raffle start`                           |          | `appleprison.admin.raffle` |                                            |
| `/raffle draw`                            |          | `appleprison.admin.raffle` |                                            |
| `/raffle cancel`                          |          | `appleprison.admin.raffle` |                                            |
| `/raffle extend <time>`                   |          | `appleprison.admin.raffle` |                                            |
| `/raffle reload`                          |          | `appleprison.admin.raffle` |                                            |



### Bosses



| Command                    | Aliases | Permission                 | Notes                                  |
|----------------------------|---------|----------------------------|----------------------------------------|
| `/boss`                    | /bosses | \-                         | Main command (commands.yml key `boss`) |
| `/boss list`               |         | \-                         |                                        |
| `/boss spawn <boss>`       |         | `appleprison.admin.bosses` |                                        |
| `/boss kill <boss>`        |         | `appleprison.admin.bosses` |                                        |
| `/boss setlocation <boss>` |         | `appleprison.admin.bosses` | players only                           |
| `/boss reload`             |         | `appleprison.admin.bosses` |                                        |



### Sockets



| Command                                | Aliases                 | Permission                  | Notes                                     |
|----------------------------------------|-------------------------|-----------------------------|-------------------------------------------|
| `/sockets`                             | /crystals, /attachments | \-                          | Main command (commands.yml key `sockets`) |
| `/sockets reload`                      |                         | `appleprison.admin.sockets` |                                           |
| `/sockets give <player> <id> [amount]` |                         | `appleprison.admin.sockets` |                                           |



### Black market



| Command               | Aliases | Permission                      | Notes                                         |
|-----------------------|---------|---------------------------------|-----------------------------------------------|
| `/blackmarket`        | /bm     | \-                              | Main command (commands.yml key `blackmarket`) |
| `/blackmarket rotate` |         | `appleprison.admin.blackmarket` |                                               |
| `/blackmarket reload` |         | `appleprison.admin.blackmarket` |                                               |



### Vaults



| Command                        | Aliases              | Permission                 | Notes                                    |
|--------------------------------|----------------------|----------------------------|------------------------------------------|
| `/pv`                          | /vault, /playervault | \-                         | Main command (commands.yml key `vaults`) |
| `/pv rename <number> <name>`   |                      | \-                         | players only                             |
| `/pv icon <number> <material>` |                      | \-                         | players only                             |
| `/pv reload`                   |                      | `appleprison.admin.vaults` |                                          |



### Momentum



| Command                           | Aliases | Permission                   | Notes                                      |
|-----------------------------------|---------|------------------------------|--------------------------------------------|
| `/momentum`                       | /mom    | \-                           | Main command (commands.yml key `momentum`) |
| `/momentum status`                |         | \-                           | players only                               |
| `/momentum toggle`                |         | \-                           | players only                               |
| `/momentum set <player> <amount>` |         | `appleprison.admin.momentum` |                                            |
| `/momentum add <player> <amount>` |         | `appleprison.admin.momentum` |                                            |
| `/momentum reset <player>`        |         | `appleprison.admin.momentum` |                                            |
| `/momentum reload`                |         | `appleprison.admin.momentum` |                                            |



### Mine bosses



| Command                              | Aliases     | Permission                   | Notes                                      |
|--------------------------------------|-------------|------------------------------|--------------------------------------------|
| `/mineboss`                          | /mboss, /mb | \-                           | Main command (commands.yml key `mineboss`) |
| `/mineboss admin`                    |             | `appleprison.admin.mineboss` | players only                               |
| `/mineboss spawn [type] [mine]`      |             | `appleprison.admin.mineboss` |                                            |
| `/mineboss despawn [mine\|all]`       |             | `appleprison.admin.mineboss` |                                            |
| `/mineboss progress <mine> <amount>` |             | `appleprison.admin.mineboss` |                                            |
| `/mineboss reload`                   |             | `appleprison.admin.mineboss` |                                            |



### Mutations



| Command                                  | Aliases            | Permission                    | Notes                                       |
|------------------------------------------|--------------------|-------------------------------|---------------------------------------------|
| `/mutations`                             | /mutation, /mutate | \-                            | Main command (commands.yml key `mutations`) |
| `/mutations start [mine] [type] [block]` |                    | `appleprison.admin.mutations` |                                             |
| `/mutations stop [mine\|all]`             |                    | `appleprison.admin.mutations` |                                             |
| `/mutations list`                        |                    | `appleprison.admin.mutations` |                                             |
| `/mutations reload`                      |                    | `appleprison.admin.mutations` |                                             |



### Collections



| Command                                      | Aliases             | Permission                      | Notes                                         |
|----------------------------------------------|---------------------|---------------------------------|-----------------------------------------------|
| `/collections`                               | /collection, /album | \-                              | Main command (commands.yml key `collections`) |
| `/collections reset <player> [entry]`        |                     | `appleprison.admin.collections` |                                               |
| `/collections add <player> <entry> <amount>` |                     | `appleprison.admin.collections` |                                               |
| `/collections reload`                        |                     | `appleprison.admin.collections` |                                               |



### Daily modifiers



| Command                  | Aliases                            | Permission                    | Notes                                       |
|--------------------------|------------------------------------|-------------------------------|---------------------------------------------|
| `/modifiers`             | /modifier, /today, /daily-modifier | \-                            | Main command (commands.yml key `modifiers`) |
| `/modifiers admin`       |                                    | `appleprison.admin.modifiers` | players only                                |
| `/modifiers reroll`      |                                    | `appleprison.admin.modifiers` |                                             |
| `/modifiers set <id...>` |                                    | `appleprison.admin.modifiers` |                                             |
| `/modifiers clear`       |                                    | `appleprison.admin.modifiers` |                                             |
| `/modifiers list`        |                                    | `appleprison.admin.modifiers` |                                             |
| `/modifiers reload`      |                                    | `appleprison.admin.modifiers` |                                             |



### Blacklight



| Command                   | Aliases        | Permission                     | Notes                                        |
|---------------------------|----------------|--------------------------------|----------------------------------------------|
| `/blacklight`             | /bl, /blackout | \-                             | Main command (commands.yml key `blacklight`) |
| `/blacklight status`      |                | \-                             |                                              |
| `/blacklight mobs`        |                | \-                             | players only                                 |
| `/blacklight start`       |                | `appleprison.admin.blacklight` |                                              |
| `/blacklight stop`        |                | `appleprison.admin.blacklight` |                                              |
| `/blacklight next <days>` |                | `appleprison.admin.blacklight` |                                              |
| `/blacklight reload`      |                | `appleprison.admin.blacklight` |                                              |



### Settings



| Command                 | Aliases                        | Permission                   | Notes                                      |
|-------------------------|--------------------------------|------------------------------|--------------------------------------------|
| `/settings`             | /setting, /prefs, /preferences | \-                           | Main command (commands.yml key `settings`) |
| `/settings toggle <id>` |                                | \-                           | players only                               |
| `/settings reset`       |                                | \-                           | players only                               |
| `/settings reload`      |                                | `appleprison.admin.settings` |                                            |



### Leaderboards



| Command                        | Aliases               | Permission                       | Notes                                 |
|--------------------------------|-----------------------|----------------------------------|---------------------------------------|
| `/top`                         | /leaderboard, /baltop | \-                               | Main command (commands.yml key `top`) |
| `/top reload`                  |                       | `appleprison.admin.leaderboards` |                                       |
| `/top hologram <board\|remove>` |                       | `appleprison.admin.leaderboards` | players only                          |



### Vouchers



| Command                                        | Aliases   | Permission                   | Notes                                     |
|------------------------------------------------|-----------|------------------------------|-------------------------------------------|
| `/voucher`                                     | /vouchers | `appleprison.admin.vouchers` | Main command (commands.yml key `voucher`) |
| `/voucher list`                                |           | `appleprison.admin.vouchers` |                                           |
| `/voucher reload`                              |           | `appleprison.admin.vouchers` |                                           |
| `/voucher give <player\|@online> <id> [amount]` |           | `appleprison.admin.vouchers` |                                           |
| `/voucher giveall <id> [amount]`               |           | `appleprison.admin.vouchers` |                                           |



### Tournaments



| Command                             | Aliases                | Permission                      | Notes                                        |
|-------------------------------------|------------------------|---------------------------------|----------------------------------------------|
| `/tournament`                       | /tourney, /tournaments | \-                              | Main command (commands.yml key `tournament`) |
| `/tournament start [id] [duration]` |                        | `appleprison.admin.tournaments` |                                              |
| `/tournament stop`                  |                        | `appleprison.admin.tournaments` |                                              |
| `/tournament reload`                |                        | `appleprison.admin.tournaments` |                                              |



### Orbs



| Command                     | Aliases            | Permission               | Notes                                  |
|-----------------------------|--------------------|--------------------------|----------------------------------------|
| `/orbs`                     | /poweruporbs, /orb | \-                       | Main command (commands.yml key `orbs`) |
| `/orbs spawn <mine> [type]` |                    | `appleprison.admin.orbs` |                                        |
| `/orbs clear`               |                    | `appleprison.admin.orbs` |                                        |
| `/orbs reload`              |                    | `appleprison.admin.orbs` |                                        |



### Milestones



| Command                        | Aliases                        | Permission                     | Notes                                        |
|--------------------------------|--------------------------------|--------------------------------|----------------------------------------------|
| `/milestones`                  | /milestone, /goals, /community | `appleprison.milestones`       | Main command (commands.yml key `milestones`) |
| `/milestones top`              |                                | `appleprison.milestones`       |                                              |
| `/milestones bar`              |                                | `appleprison.milestones`       | players only                                 |
| `/milestones add <blocks>`     |                                | `appleprison.admin.milestones` |                                              |
| `/milestones trigger <goalId>` |                                | `appleprison.admin.milestones` |                                              |
| `/milestones reset`            |                                | `appleprison.admin.milestones` |                                              |
| `/milestones reload`           |                                | `appleprison.admin.milestones` |                                              |



### Trade and jackpot



| Command                  | Aliases | Permission                | Notes                                     |
|--------------------------|---------|---------------------------|-------------------------------------------|
| `/trade`                 | /trades | `appleprison.trade`       | Main command (commands.yml key `trade`)   |
| `/trade accept`          |         | `appleprison.trade`       | players only                              |
| `/trade deny`            |         | `appleprison.trade`       | players only                              |
| `/trade toggle`          |         | `appleprison.trade`       | players only                              |
| `/trade reload`          |         | `appleprison.admin.trade` |                                           |
| `/jackpot`               | /jp     | `appleprison.jackpot`     | Main command (commands.yml key `jackpot`) |
| `/jackpot join <amount>` |         | `appleprison.jackpot`     | players only                              |
| `/jackpot draw`          |         | `appleprison.admin.trade` |                                           |



### Ascension



| Command                                 | Aliases                     | Permission                    | Notes                                       |
|-----------------------------------------|-----------------------------|-------------------------------|---------------------------------------------|
| `/ascension`                            | /ascend, /perks, /artifacts | `appleprison.ascension`       | Main command (commands.yml key `ascension`) |
| `/ascension give <player> <id> [level]` |                             | `appleprison.admin.ascension` |                                             |
| `/ascension reset <player>`             |                             | `appleprison.admin.ascension` |                                             |
| `/ascension reload`                     |                             | `appleprison.admin.ascension` |                                             |



### Menu



| Command           | Aliases               | Permission               | Notes                                  |
|-------------------|-----------------------|--------------------------|----------------------------------------|
| `/menu`           | /hub, /prison, /menus | `appleprison.menu`       | Main command (commands.yml key `menu`) |
| `/menu customize` |                       | `appleprison.menu`       |                                        |
| `/menu reload`    |                       | `appleprison.admin.menu` |                                        |



### Studio



| Command                   | Aliases                           | Permission                 | Notes                                    |
|---------------------------|-----------------------------------|----------------------------|------------------------------------------|
| `/studio`                 | /editor, /serverstudio, /apstudio | `appleprison.admin.studio` | Main command (commands.yml key `studio`) |
| `/studio open <category>` |                                   | `appleprison.admin.studio` | players only                             |
| `/studio modules`         |                                   | `appleprison.admin.studio` | players only                             |
| `/studio files [folder]`  |                                   | `appleprison.admin.studio` | players only                             |



### Scoreboard



| Command              | Aliases     | Permission                   | Notes                                        |
|----------------------|-------------|------------------------------|----------------------------------------------|
| `/scoreboard`        | /sb, /board | `appleprison.scoreboard.use` | Main command (commands.yml key `scoreboard`) |
| `/scoreboard toggle` |             | `appleprison.scoreboard.use` | players only                                 |
| `/scoreboard on`     |             | `appleprison.scoreboard.use` | players only                                 |
| `/scoreboard off`    |             | `appleprison.scoreboard.use` | players only                                 |



### Discord



| Command                               | Aliases | Permission                  | Notes                                     |
|---------------------------------------|---------|-----------------------------|-------------------------------------------|
| `/discord`                            | /dc     | \-                          | Main command (commands.yml key `discord`) |
| `/discord reload`                     |         | `appleprison.admin.discord` |                                           |
| `/discord test [key]`                 |         | `appleprison.admin.discord` |                                           |
| `/discord leaderboard`                |         | `appleprison.admin.discord` |                                           |
| `/discord announce <title>\|<message>` |         | `appleprison.admin.discord` |                                           |





A permission of `-` means the command checks none itself. Some still check inside, for example the pay and withdraw sub-commands check `appleprison.currency.<id>.pay` and `.withdraw`.

---

| [← Previous: Main config (config.yml)](Main-config-config-yml.md) | Page 4 of 120 · General | [Next: Permissions →](Permissions.md) |
|:---|:---:|---:|
