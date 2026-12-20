| [← Previous: Tournaments](Tournaments.md) | Page 48 of 120 · Modules | [Next: Milestones →](Milestones.md) |
|:---|:---:|---:|

Glowing floating powerup orbs inside mines with smooth bobbing/spinning, zero-hitbox raycast claiming (never blocks pickaxe mining), and an opening burst animation.

Module id `orbs` in `config.yml` · config `orbs.yml`

- Orb types: PROC_BOOST, TOKEN_FRENZY, XP_OVERDRIVE, HASTE_BLITZ, INSTANT_RESET, CURRENCY.

## Commands



| Command                     | Aliases            | Permission               | Notes                                  |
|-----------------------------|--------------------|--------------------------|----------------------------------------|
| `/orbs`                     | /poweruporbs, /orb | \-                       | Main command (commands.yml key `orbs`) |
| `/orbs spawn <mine> [type]` |                    | `appleprison.admin.orbs` |                                        |
| `/orbs clear`               |                    | `appleprison.admin.orbs` |                                        |
| `/orbs reload`              |                    | `appleprison.admin.orbs` |                                        |



## Configuration: `orbs.yml`

Keys from the default `orbs.yml`, with the comment written above each key. See [Default files](File-orbs-yml.md) for the full file.



| Key                                     | Default                                                 | What it does                                                      |
|-----------------------------------------|---------------------------------------------------------|-------------------------------------------------------------------|
| `menu`                                  | `(section)`                                             |                                                                   |
| `menu.use-dialog`                       | `true`                                                  |                                                                   |
| `use-custom-model`                      | `false`                                                 | Set true when ApplePrison-Java.zip is hosted & loaded by players  |
| `spawn`                                 | `(section)`                                             |                                                                   |
| `spawn.interval-seconds`                | `120`                                                   | How often the spawner checks active mines (120s = 2 minutes)      |
| `spawn.chance`                          | `0.45`                                                  | Chance (0.0 - 1.0) per interval to spawn an orb in an active mine |
| `spawn.despawn-seconds`                 | `90`                                                    | How long an unclaimed orb remains before despawning               |
| `spawn.max-per-mine`                    | `1`                                                     | Maximum concurrent orbs per mine                                  |
| `spawn.only-when-players-nearby`        | `true`                                                  | Only spawn orbs in mines that have a player nearby                |
| `spawn.nearby-radius`                   | `96.0`                                                  |                                                                   |
| `types`                                 | `(section)`                                             |                                                                   |
| `types.proc-boost`                      | `(section)`                                             |                                                                   |
| `types.proc-boost.enabled`              | `true`                                                  |                                                                   |
| `types.proc-boost.display-name`         | `"&#FFD000⚡ 2x Proc Chance Orb"`                       |                                                                   |
| `types.proc-boost.description`          | `"Doubles all enchant proc chances for 30s"`            |                                                                   |
| `types.proc-boost.effect`               | `PROC_BOOST`                                            |                                                                   |
| `types.proc-boost.material`             | `NETHER_STAR`                                           |                                                                   |
| `types.proc-boost.model`                | `"appleprison:orb_proc_boost"`                          |                                                                   |
| `types.proc-boost.custom-model-data`    | `9701`                                                  |                                                                   |
| `types.proc-boost.glow-color`           | `"#FFD000"`                                             |                                                                   |
| `types.proc-boost.particle`             | `END_ROD`                                               |                                                                   |
| `types.proc-boost.sound`                | `"entity.player.levelup 1 1.6"`                         |                                                                   |
| `types.proc-boost.multiplier`           | `2.0`                                                   |                                                                   |
| `types.proc-boost.duration-seconds`     | `30`                                                    |                                                                   |
| `types.proc-boost.weight`               | `22`                                                    |                                                                   |
| `types.token-frenzy`                    | `(section)`                                             |                                                                   |
| `types.token-frenzy.enabled`            | `true`                                                  |                                                                   |
| `types.token-frenzy.display-name`       | `"&#80FF00✦ Token Frenzy Orb"`                          |                                                                   |
| `types.token-frenzy.description`        | `"Grants 2x Tokens earned while mining for 30s"`        |                                                                   |
| `types.token-frenzy.effect`             | `TOKEN_FRENZY`                                          |                                                                   |
| `types.token-frenzy.material`           | `SUNFLOWER`                                             |                                                                   |
| `types.token-frenzy.model`              | `"appleprison:orb_token_frenzy"`                        |                                                                   |
| `types.token-frenzy.custom-model-data`  | `9702`                                                  |                                                                   |
| `types.token-frenzy.glow-color`         | `"#80FF00"`                                             |                                                                   |
| `types.token-frenzy.particle`           | `HAPPY_VILLAGER`                                        |                                                                   |
| `types.token-frenzy.sound`              | `"entity.experience_orb.pickup 1 1.3"`                  |                                                                   |
| `types.token-frenzy.currency`           | `tokens`                                                |                                                                   |
| `types.token-frenzy.multiplier`         | `2.0`                                                   |                                                                   |
| `types.token-frenzy.duration-seconds`   | `30`                                                    |                                                                   |
| `types.token-frenzy.weight`             | `24`                                                    |                                                                   |
| `types.gem-surge`                       | `(section)`                                             |                                                                   |
| `types.gem-surge.enabled`               | `true`                                                  |                                                                   |
| `types.gem-surge.display-name`          | `"&#22C55E❖ Gem Surge Orb"`                             |                                                                   |
| `types.gem-surge.description`           | `"Grants 2x Gems earned while mining for 30s"`          |                                                                   |
| `types.gem-surge.effect`                | `TOKEN_FRENZY`                                          |                                                                   |
| `types.gem-surge.material`              | `EMERALD`                                               |                                                                   |
| `types.gem-surge.glow-color`            | `"#22C55E"`                                             |                                                                   |
| `types.gem-surge.particle`              | `COMPOSTER`                                             |                                                                   |
| `types.gem-surge.sound`                 | `"block.amethyst_block.chime 1 1.4"`                    |                                                                   |
| `types.gem-surge.currency`              | `gems`                                                  |                                                                   |
| `types.gem-surge.multiplier`            | `2.0`                                                   |                                                                   |
| `types.gem-surge.duration-seconds`      | `30`                                                    |                                                                   |
| `types.gem-surge.weight`                | `16`                                                    |                                                                   |
| `types.xp-overdrive`                    | `(section)`                                             |                                                                   |
| `types.xp-overdrive.enabled`            | `true`                                                  |                                                                   |
| `types.xp-overdrive.display-name`       | `"&#B06AFF★ Pickaxe XP Overdrive"`                      |                                                                   |
| `types.xp-overdrive.description`        | `"Grants 3x Pickaxe XP for 45s"`                        |                                                                   |
| `types.xp-overdrive.effect`             | `XP_OVERDRIVE`                                          |                                                                   |
| `types.xp-overdrive.material`           | `EXPERIENCE_BOTTLE`                                     |                                                                   |
| `types.xp-overdrive.glow-color`         | `"#B06AFF"`                                             |                                                                   |
| `types.xp-overdrive.particle`           | `ENCHANT`                                               |                                                                   |
| `types.xp-overdrive.sound`              | `"entity.player.levelup 1 1.2"`                         |                                                                   |
| `types.xp-overdrive.multiplier`         | `3.0`                                                   |                                                                   |
| `types.xp-overdrive.duration-seconds`   | `45`                                                    |                                                                   |
| `types.xp-overdrive.weight`             | `14`                                                    |                                                                   |
| `types.mining-blitz`                    | `(section)`                                             |                                                                   |
| `types.mining-blitz.enabled`            | `true`                                                  |                                                                   |
| `types.mining-blitz.display-name`       | `"&#FF8A00☄ Mining Blitz Orb"`                          |                                                                   |
| `types.mining-blitz.description`        | `"Grants Haste V, Speed II & 1.5x Procs for 25s"`       |                                                                   |
| `types.mining-blitz.effect`             | `HASTE_BLITZ`                                           |                                                                   |
| `types.mining-blitz.material`           | `BLAZE_POWDER`                                          |                                                                   |
| `types.mining-blitz.glow-color`         | `"#FF8A00"`                                             |                                                                   |
| `types.mining-blitz.particle`           | `FLAME`                                                 |                                                                   |
| `types.mining-blitz.sound`              | `"entity.blaze.shoot 0.8 1.3"`                          |                                                                   |
| `types.mining-blitz.multiplier`         | `1.5`                                                   |                                                                   |
| `types.mining-blitz.duration-seconds`   | `25`                                                    |                                                                   |
| `types.mining-blitz.weight`             | `12`                                                    |                                                                   |
| `types.instant-reset`                   | `(section)`                                             |                                                                   |
| `types.instant-reset.enabled`           | `true`                                                  |                                                                   |
| `types.instant-reset.display-name`      | `"&#5DDCFF❄ Instant Reset Orb"`                         |                                                                   |
| `types.instant-reset.description`       | `"Instantly refills the entire mine with fresh blocks"` |                                                                   |
| `types.instant-reset.effect`            | `INSTANT_RESET`                                         |                                                                   |
| `types.instant-reset.material`          | `BEACON`                                                |                                                                   |
| `types.instant-reset.model`             | `"appleprison:orb_instant_reset"`                       |                                                                   |
| `types.instant-reset.custom-model-data` | `9703`                                                  |                                                                   |
| `types.instant-reset.glow-color`        | `"#5DDCFF"`                                             |                                                                   |
| `types.instant-reset.particle`          | `CLOUD`                                                 |                                                                   |
| `types.instant-reset.sound`             | `"entity.generic.explode 0.7 1.4"`                      |                                                                   |
| `types.instant-reset.weight`            | `7`                                                     |                                                                   |
| `types.jackpot-orb`                     | `(section)`                                             |                                                                   |
| `types.jackpot-orb.enabled`             | `true`                                                  |                                                                   |
| `types.jackpot-orb.display-name`        | `"&#FFD700♛ Jackpot Orb"`                               |                                                                   |
| `types.jackpot-orb.description`         | `"Instantly awards a massive +50K Token burst"`         |                                                                   |
| `types.jackpot-orb.effect`              | `CURRENCY`                                              |                                                                   |
| `types.jackpot-orb.material`            | `GOLD_BLOCK`                                            |                                                                   |
| `types.jackpot-orb.glow-color`          | `"#FFD700"`                                             |                                                                   |
| `types.jackpot-orb.particle`            | `TOTEM_OF_UNDYING`                                      |                                                                   |
| `types.jackpot-orb.sound`               | `"ui.toast.challenge_complete 0.8 1.2"`                 |                                                                   |
| `types.jackpot-orb.currency`            | `tokens`                                                |                                                                   |
| `types.jackpot-orb.amount`              | `50000`                                                 |                                                                   |
| `types.jackpot-orb.weight`              | `5`                                                     |                                                                   |

---

| [← Previous: Tournaments](Tournaments.md) | Page 48 of 120 · Modules | [Next: Milestones →](Milestones.md) |
|:---|:---:|---:|
