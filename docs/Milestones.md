| [← Previous: Powerup orbs](Powerup-orbs.md) | Page 49 of 120 · Modules | [Next: Trade and jackpot →](Trade-and-jackpot.md) |
|:---|:---:|---:|

Global Block Milestones & Community Goals (/milestones). Server-wide block counter persisted in KeyValueStore that automatically triggers configurable Frenzy Events, Boss Raids, Key-All commands, currency payouts, and top-contributor rewards.

Module id `milestones` in `config.yml` · config `milestones.yml`

## Commands



| Command                        | Aliases                        | Permission                     | Notes                                        |
|--------------------------------|--------------------------------|--------------------------------|----------------------------------------------|
| `/milestones`                  | /milestone, /goals, /community | `appleprison.milestones`       | Main command (commands.yml key `milestones`) |
| `/milestones top`              |                                | `appleprison.milestones`       |                                              |
| `/milestones bar`              |                                | `appleprison.milestones`       | players only                                 |
| `/milestones add <blocks>`     |                                | `appleprison.admin.milestones` |                                              |
| `/milestones trigger <goalId>` |                                | `appleprison.admin.milestones` |                                              |
| `/milestones reset`            |                                | `appleprison.admin.milestones` |                                              |
| `/milestones reload`           |                                | `appleprison.admin.milestones` |                                              |



## Configuration: `milestones.yml`

Keys from the default `milestones.yml`, with the comment written above each key. See [Default files](File-milestones-yml.md) for the full file.



| Key                                     | Default                                                      | What it does |
|-----------------------------------------|--------------------------------------------------------------|--------------|
| `auto-reset-cycle`                      | `true`                                                       |              |
| `cycle-scale`                           | `1.25`                                                       |              |
| `save-interval-seconds`                 | `30`                                                         |              |
| `bossbar`                               | `(section)`                                                  |              |
| `bossbar.enabled`                       | `true`                                                       |              |
| `bossbar.color`                         | `PURPLE`                                                     |              |
| `bossbar.style`                         | `SEGMENTED_10`                                               |              |
| `bossbar.title`                         | `"&#FF8A00Community Goal: {goal} &8• &f{blocks}/{target} &…` |              |
| `goals`                                 | `(section)`                                                  |              |
| `goals.first-spark`                     | `(section)`                                                  |              |
| `goals.first-spark.display`             | `"&#FFD000First Spark"`                                      |              |
| `goals.first-spark.description`         | `"Mine 250,000 blocks together to trigger a Token Rush!"`    |              |
| `goals.first-spark.icon`                | `SUNFLOWER`                                                  |              |
| `goals.first-spark.target`              | `250000`                                                     |              |
| `goals.first-spark.trigger-event`       | `"token-rush"`                                               |              |
| `goals.first-spark.event-duration`      | `900`                                                        |              |
| `goals.first-spark.min-contribution`    | `0`                                                          |              |
| `goals.first-spark.rewards`             | `(section)`                                                  |              |
| `goals.first-spark.commands`            | `(section)`                                                  |              |
| `goals.first-spark.top-rewards`         | `(section)`                                                  |              |
| `goals.first-spark.broadcast`           | `"&#FF8A00[Milestones] &fCommunity Goal {goal} &freached (…` |              |
| `goals.first-spark.sound`               | `UI_TOAST_CHALLENGE_COMPLETE`                                |              |
| `goals.gem-eruption`                    | `(section)`                                                  |              |
| `goals.gem-eruption.display`            | `"&#00E5FFGem Eruption"`                                     |              |
| `goals.gem-eruption.description`        | `"Mine 1,000,000 blocks together to trigger Gem Shower + K…` |              |
| `goals.gem-eruption.icon`               | `EMERALD`                                                    |              |
| `goals.gem-eruption.target`             | `1000000`                                                    |              |
| `goals.gem-eruption.trigger-event`      | `"gem-shower"`                                               |              |
| `goals.gem-eruption.event-duration`     | `1200`                                                       |              |
| `goals.gem-eruption.min-contribution`   | `100`                                                        |              |
| `goals.gem-eruption.rewards`            | `(section)`                                                  |              |
| `goals.gem-eruption.commands`           | `[]`                                                         |              |
| `goals.gem-eruption.top-rewards`        | `(section)`                                                  |              |
| `goals.gem-eruption.broadcast`          | `"&#00E5FF[Milestones] &fCommunity Goal {goal} &freached (…` |              |
| `goals.gem-eruption.sound`              | `ENTITY_ENDER_DRAGON_GROWL`                                  |              |
| `goals.boss-awakening`                  | `(section)`                                                  |              |
| `goals.boss-awakening.display`          | `"&#FF6B6BBoss Awakening"`                                   |              |
| `goals.boss-awakening.description`      | `"Mine 5,000,000 blocks together to summon The Rotten King…` |              |
| `goals.boss-awakening.icon`             | `ZOMBIE_HEAD`                                                |              |
| `goals.boss-awakening.target`           | `5000000`                                                    |              |
| `goals.boss-awakening.trigger-event`    | `"harvest-festival"`                                         |              |
| `goals.boss-awakening.event-duration`   | `1800`                                                       |              |
| `goals.boss-awakening.trigger-boss`     | `"rotten-king"`                                              |              |
| `goals.boss-awakening.min-contribution` | `500`                                                        |              |
| `goals.boss-awakening.rewards`          | `(section)`                                                  |              |
| `goals.boss-awakening.commands`         | `[]`                                                         |              |
| `goals.boss-awakening.top-rewards`      | `(section)`                                                  |              |
| `goals.boss-awakening.broadcast`        | `"&#FF6B6B[Milestones] &fCommunity Goal {goal} &freached (…` |              |
| `goals.boss-awakening.sound`            | `ENTITY_WITHER_SPAWN`                                        |              |
| `goals.mega-frenzy`                     | `(section)`                                                  |              |
| `goals.mega-frenzy.display`             | `"&#B36BFFMega Frenzy"`                                      |              |
| `goals.mega-frenzy.description`         | `"Mine 10,000,000 blocks together for massive server-wide …` |              |
| `goals.mega-frenzy.icon`                | `NETHER_STAR`                                                |              |
| `goals.mega-frenzy.target`              | `10000000`                                                   |              |
| `goals.mega-frenzy.trigger-event`       | `"token-rush"`                                               |              |
| `goals.mega-frenzy.event-duration`      | `3600`                                                       |              |
| `goals.mega-frenzy.min-contribution`    | `1000`                                                       |              |
| `goals.mega-frenzy.rewards`             | `(section)`                                                  |              |
| `goals.mega-frenzy.commands`            | `[]`                                                         |              |
| `goals.mega-frenzy.top-rewards`         | `(section)`                                                  |              |
| `goals.mega-frenzy.broadcast`           | `"&#B36BFF[Milestones] &fMEGA GOAL {goal} &freached ({bloc…` |              |
| `goals.mega-frenzy.sound`               | `UI_TOAST_CHALLENGE_COMPLETE`                                |              |

---

| [← Previous: Powerup orbs](Powerup-orbs.md) | Page 49 of 120 · Modules | [Next: Trade and jackpot →](Trade-and-jackpot.md) |
|:---|:---:|---:|
