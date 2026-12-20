| [← Previous: Known issues in 1.1.0](Known-issues-in-1-1-0.md) | Page 61 of 120 · Developers | [Next: API reference →](API-reference.md) |
|:---|:---:|---:|

Hook into ApplePrison from your own plugin. API version 1.4.0.

## Setup

Add the ApplePrison jar as a compile-only dependency (it is not on a public Maven repository) and depend on it in your `plugin.yml`.



    // build.gradle.kts
    dependencies {
        compileOnly("io.papermc.paper:paper-api:1.21.4-R0.1-SNAPSHOT")
        compileOnly(files("libs/ApplePrison-1.1.0-unobfuscated.jar"))
    }





    # plugin.yml
    depend: [ApplePrison]      # or softdepend





Compile against the unobfuscated jar. The `gg.appleprison.api` package keeps its names in the release jar too.



## Getting the API



    ApplePrisonAPI api = ApplePrisonAPI.get();
    api.currencies().give(player, "tokens", 500, TransactionCause.API);



- Core services (`currencies`, `moduleApi`, `configApi`, `messageApi`, `players`, `version` ...) are never null.
- Feature services return **null** when their module is off. Check before use.
- Call methods on the main thread unless the method says otherwise. Listen for `ApplePrisonReadyEvent` to know everything is loaded.

## Services



| Method                                                         | Service                                                                                 |
|----------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| `CurrencyAPI currencies()`                                     |                                                                                         |
| `MultiplierAPI multipliers()`                                  |                                                                                         |
| `ProgressionAPI progression()`                                 |                                                                                         |
| `EnchantAPI enchants()`                                        |                                                                                         |
| `MineAPI mines()`                                              |                                                                                         |
| `GangAPI gangs()`                                              |                                                                                         |
| `EventAPI events()`                                            |                                                                                         |
| `BossAPI bosses()`                                             |                                                                                         |
| `PickaxeAPI pickaxes()`                                        |                                                                                         |
| `VaultAPI vaults()`                                            |                                                                                         |
| `SettingsAPI settings()`                                       |                                                                                         |
| `MilestoneAPI milestones()`                                    |                                                                                         |
| `TradeAPI trade()`                                             |                                                                                         |
| `AscensionAPI ascension()`                                     |                                                                                         |
| `gg.appleprison.api.module.ModuleAPI moduleApi()`              | Enable, disable and reload modules, list their config files.                            |
| `gg.appleprison.api.config.ConfigAPI configApi()`              | Read and change any ApplePrison config file, apply it live, register config migrations. |
| `gg.appleprison.api.message.MessageAPI messageApi()`           | Format and send ApplePrison messages, override them, add your own keys.                 |
| `gg.appleprison.api.player.PlayerDataAPI players()`            | Player profiles, including a free key/value store for add-ons.                          |
| `gg.appleprison.api.version.VersionAPI version()`              | Plugin version, build info and update state.                                            |
| `gg.appleprison.api.privatemine.PrivateMineAPI privateMines()` |                                                                                         |
| `gg.appleprison.api.pet.PetAPI pets()`                         |                                                                                         |
| `gg.appleprison.api.robot.RobotAPI robots()`                   |                                                                                         |
| `gg.appleprison.api.quest.QuestAPI quests()`                   |                                                                                         |
| `gg.appleprison.api.pass.BattlePassAPI battlePass()`           |                                                                                         |
| `gg.appleprison.api.sell.SellAPI selling()`                    |                                                                                         |
| `gg.appleprison.api.bomb.BombAPI bombs()`                      |                                                                                         |
| `gg.appleprison.api.armor.ArmorAPI armor()`                    |                                                                                         |
| `gg.appleprison.api.job.JobAPI jobs()`                         |                                                                                         |
| `gg.appleprison.api.leaderboard.LeaderboardAPI leaderboards()` |                                                                                         |
| `gg.appleprison.api.scoreboard.ScoreboardAPI scoreboard()`     | The sidebar scoreboard. Null when the scoreboard module is off.                         |



## Enums



| Enum               | Values                                                                          |
|--------------------|---------------------------------------------------------------------------------|
| `BreakSource`      | PLAYER, ENCHANT, BOMB, NUKE, PET, ROBOT, API                                    |
| `TransactionCause` | Multiplied: MINING, ENCHANT, SELL, AUTOMINER, ROBOT. Others are not multiplied. |

---

| [← Previous: Known issues in 1.1.0](Known-issues-in-1-1-0.md) | Page 61 of 120 · Developers | [Next: API reference →](API-reference.md) |
|:---|:---:|---:|
