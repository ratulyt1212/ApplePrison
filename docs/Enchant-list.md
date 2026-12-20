| [← Previous: Discord](Discord.md) | Page 56 of 120 · Enchants | [Next: Customization guides →](Customization-guides.md) |
|:---|:---:|---:|

Every enchant is one file in enchants/. Its type: key picks the behaviour, so you can make a new enchant by copying a file.

## Make a new enchant without code

1.  Copy a file in `plugins/ApplePrison/enchants/`, for example `tokenator.yml` to `gemfinder.yml`.
2.  Change `display-name`, `icon.slot`, `cost` and `settings` (for a currency finder, the currency).
3.  Run `/ap reload enchants`. The new enchant shows in `/enchant`.

## Keys every enchant file has



| Key                                                               | What it does                              |
|-------------------------------------------------------------------|-------------------------------------------|
| `type`                                                            | Behaviour, see the types below            |
| `enabled`                                                         | On or off                                 |
| `display-name, color, description`                                | How it looks                              |
| `category`                                                        | Menu category                             |
| `icon.material / slot / model / custom-model-data / bedrock-icon` | Menu icon and its slot                    |
| `max-level`                                                       | Highest level. 0 or less means no limit   |
| `required-pickaxe-level`                                          | Pickaxe level needed                      |
| `cost.currency / cost.formula`                                    | Price of each level, formula uses `level` |
| `refund-percent`                                                  | Refund when disenchanting                 |
| `chance / max-chance / true-max-chance`                           | Proc chance formula and caps              |
| `proc-every-blocks`                                               | Proc every N blocks instead of a chance   |
| `ascension.enabled / max / currency / cost / bonus-per-level`     | Ascension levels past max                 |
| `autominer`                                                       | Also works in the autominer               |
| `message`                                                         | Proc message                              |
| `chain`                                                           | Enchant that triggers after this one      |
| `settings`                                                        | Values for the type                       |



Global options are in `enchants.yml`: `only-in-mines`, `max-blocks-per-activation` (20000), animation limits, `max-levels-per-purchase`, `buy-partial`, `confirm-big-buy`, `cost-multiplier` and the enchant and disenchant menu layouts.

## Types

`autosell``black-hole``booster``chrono-rift``cluster-bomb``command``currency-finder``drill``explosive``fly``fortune``fractal-pulse``frost-nova``gang-value``kaleidoscope``laser``layer``lightning``lucky-block``magnetic-surge``meteor``nova``nuke``orbital-strike``pass-xp``plasma-vortex``potion``proc-booster``quake``reaper``singularity``smite``sonic-boom``starfall``tornado``vanilla``void-beam``xp-boost`

## All 56 default enchants



| Id               | Name            | Type              | Max  | Pickaxe lvl | Cost                               | Also                 | What it does                                                                        |
|------------------|-----------------|-------------------|------|-------------|------------------------------------|----------------------|-------------------------------------------------------------------------------------|
| `autosell`       | Autosell        | `autosell`        | 1    | 1           | `tokens: 25000`                    |                      | Everything you mine is sold instantly.                                              |
| `blackhole`      | Black Hole      | `black-hole`      | 100  | 60          | `gems: 4200 * pow(1.03, level)`    | ascension            | Opens a cosmic singularity that pulls blocks inward and devours the mine.           |
| `blessing`       | Blessing        | `currency-finder` | 250  | 30          | `tokens: 1500 * pow(1.015, level)` |                      | Bless everyone online with tokens.                                                  |
| `blockbooster`   | Block Booster   | `booster`         | 100  | 20          | `tokens: 4000 * pow(1.03, level)`  |                      | Blocks count double for a short time.                                               |
| `bombfinder`     | Bomb Finder     | `command`         | 250  | 10          | `gems: 500 * pow(1.012, level)`    |                      | Find mine bombs while mining.                                                       |
| `charity`        | Charity         | `currency-finder` | 500  | 20          | `tokens: 1000 * pow(1.01, level)`  |                      | Share money with every online player.                                               |
| `chronorift`     | Chrono Rift     | `chrono-rift`     | 100  | 50          | `gems: 3500 * pow(1.03, level)`    | ascension            | Opens a hovering clockwork rift that spirals blocks apart and pulls crystal shards. |
| `clusterbomb`    | Cluster Bomb    | `cluster-bomb`    | 150  | 30          | `gems: 1200 * pow(1.02, level)`    | ascension            | Scatters bombs across the mine.                                                     |
| `drill`          | Drill           | `drill`           | 250  | 20          | `tokens: 1500 * pow(1.015, level)` | ascension            | Drills a tunnel where you look.                                                     |
| `echo`           | Echo            | `proc-booster`    | 50   | 40          | `gems: 2500 * pow(1.07, level)`    | ascension            | Every other enchant activates more often.                                           |
| `efficiency`     | Efficiency      | `vanilla`         | 200  | 0           | `tokens: 50 * pow(1.035, level)`   |                      | Mine blocks faster.                                                                 |
| `experience`     | Experience      | `xp-boost`        | 500  | 5           | `tokens: 500 * pow(1.012, level)`  | ascension            | More pickaxe xp per block.                                                          |
| `explosive`      | Explosive       | `explosive`       | 500  | 1           | `tokens: 200 * pow(1.008, level)`  | ascension            | Blows up blocks around you.                                                         |
| `fly`            | Flight          | `fly`             | 1    | 25          | `gems: 25000`                      |                      | Fly inside mines while holding the pickaxe.                                         |
| `fortune`        | Fortune         | `fortune`         | 2500 | 0           | `tokens: 150 * pow(1.0025, level)` | ascension            | More drops and more money from every block you break.                               |
| `fractalpulse`   | Fractal Pulse   | `fractal-pulse`   | 250  | 5           | `tokens: 650 * pow(1.025, level)`  | ascension            | Sends recursive branching crystal arms splitting outward across the mine.           |
| `frostnova`      | Frost Nova      | `frost-nova`      | 100  | 45          | `gems: 3000 * pow(1.03, level)`    | ascension            | Summons a glacial spire that radiates frost rings and shatters blocks in waves.     |
| `gangvalue`      | Gang Spirit     | `gang-value`      | 500  | 10          | `tokens: 700 * pow(1.01, level)`   |                      | Raises your gang's value while you mine.                                            |
| `gemfinder`      | Gem Finder      | `currency-finder` | 1500 | 10          | `tokens: 250 * pow(1.0035, level)` | autominer, ascension | Find gems while mining.                                                             |
| `haste`          | Haste           | `potion`          | 3    | 0           | `tokens: 5000 * pow(4, level)`     |                      | Haste while holding the pickaxe.                                                    |
| `jackhammer`     | Jackhammer      | `layer`           | 150  | 50          | `gems: 1500 * pow(1.02, level)`    | ascension            | Smashes several layers at once.                                                     |
| `jumpboost`      | Jump Boost      | `potion`          | 3    | 0           | `tokens: 3000 * pow(4, level)`     |                      | Jump higher while holding the pickaxe.                                              |
| `kaleidoscope`   | Kaleidoscope    | `kaleidoscope`    | 100  | 55          | `gems: 4000 * pow(1.03, level)`    | ascension            | Shatters the mine in 4-way mirrored chromatic waves with orbiting prisms.           |
| `keyall`         | Key Party       | `command`         | 100  | 50          | `gems: 3000 * pow(1.03, level)`    |                      | Gives every online player a crate key.                                              |
| `keyfinder`      | Key Finder      | `command`         | 500  | 5           | `tokens: 500 * pow(1.008, level)`  |                      | Find crate keys while mining. \<dark_gray\>Edit the commands for your crate plugin. |
| `laser`          | Laser           | `laser`           | 500  | 15          | `tokens: 800 * pow(1.01, level)`   | ascension            | Fires a laser across the whole mine.                                                |
| `layer`          | Layer           | `layer`           | 500  | 10          | `tokens: 1000 * pow(1.01, level)`  | ascension            | Removes a whole layer of the mine.                                                  |
| `lightning`      | Thunderstorm    | `lightning`       | 100  | 35          | `gems: 2800 * pow(1.03, level)`    | ascension            | Lightning strikes the mine.                                                         |
| `luckyblock`     | Lucky Apple     | `lucky-block`     | 100  | 20          | `gems: 2500 * pow(1.03, level)`    |                      | Spawns a lucky block in the mine. Break it for a random prize.                      |
| `magneticsurge`  | Magnetic Surge  | `magnetic-surge`  | 200  | 15          | `tokens: 1200 * pow(1.028, level)` | ascension            | Magnetically pulls the highest-value ores & blocks straight to your pickaxe.        |
| `merchant`       | Merchant        | `booster`         | 100  | 15          | `tokens: 5000 * pow(1.03, level)`  |                      | Short boosts to the money you earn.                                                 |
| `meteor`         | Meteor Strike   | `meteor`          | 100  | 45          | `gems: 3200 * pow(1.03, level)`    | ascension            | Calls down a meteor.                                                                |
| `nightvision`    | Night Vision    | `potion`          | 1    | 0           | `tokens: 10000`                    |                      | See clearly in dark mines.                                                          |
| `nova`           | Runic Nova      | `nova`            | 100  | 40          | `gems: 2500 * pow(1.03, level)`    | ascension            | A ring of runes spreads out and clears a wide disc.                                 |
| `nuke`           | Nuke            | `nuke`            | 100  | 75          | `gems: 5000 * pow(1.035, level)`   | ascension            | Harvests the entire mine.                                                           |
| `orbitalstrike`  | Orbital Strike  | `orbital-strike`  | 100  | 45          | `gems: 3200 * pow(1.03, level)`    | ascension            | Deploys concentric orbital TNT rings overhead and slams a circular crater.          |
| `plasmavortex`   | Plasma Vortex   | `plasma-vortex`   | 100  | 65          | `gems: 4000 * pow(1.03, level)`    | ascension            | Twin plasma orbs spiral overhead and fire arcs across the mine.                     |
| `prestigefinder` | Prestige Finder | `command`         | 100  | 60          | `gems: 2500 * pow(1.03, level)`    |                      | Rarely grants a free prestige.                                                      |
| `prismbreak`     | Prism Break     | `explosive`       | 100  | 60          | `gems: 3500 * pow(1.03, level)`    | ascension            | Shatters blocks like crystal and pays tokens and gems on top.                       |
| `quake`          | Quake           | `quake`           | 100  | 50          | `gems: 3500 * pow(1.03, level)`    | ascension            | Splits the mine with seismic fissures and hurls stone skyward.                      |
| `reaper`         | Soul Reaper     | `reaper`          | 100  | 50          | `gems: 3000 * pow(1.03, level)`    | ascension            | Souls circle you, then reap the blocks around you.                                  |
| `robotfinder`    | Robot Finder    | `command`         | 100  | 40          | `gems: 2000 * pow(1.03, level)`    |                      | Find robots that earn for you even while offline.                                   |
| `salary`         | Salary          | `currency-finder` | 500  | 5           | `tokens: 400 * pow(1.008, level)`  | autominer, ascension | Get paid money while mining.                                                        |
| `singularity`    | Singularity     | `singularity`     | 100  | 65          | `gems: 5000 * pow(1.032, level)`   | ascension            | Implodes outer blocks into a compressing core before detonating in a supernova.     |
| `smite`          | Heaven's Pillar | `smite`           | 100  | 45          | `gems: 2700 * pow(1.03, level)`    | ascension            | A beam from the sky drills a deep column.                                           |
| `sonicboom`      | Sonic Boom      | `sonic-boom`      | 250  | 10          | `tokens: 900 * pow(1.025, level)`  | ascension            | Fires an expanding directional shockwave cone in the direction you are mining.      |
| `speed`          | Speed           | `potion`          | 3    | 0           | `tokens: 3000 * pow(4, level)`     |                      | Run faster while holding the pickaxe.                                               |
| `starfall`       | Starfall        | `starfall`        | 100  | 55          | `gems: 3300 * pow(1.03, level)`    | ascension            | Stars rain down around you.                                                         |
| `tokenfinder`    | Token Finder    | `currency-finder` | 2500 | 1           | `tokens: 100 * pow(1.0028, level)` | autominer, ascension | Find tokens while mining.                                                           |
| `tokenmerchant`  | Token Merchant  | `booster`         | 100  | 25          | `gems: 3000 * pow(1.03, level)`    |                      | Short boosts to the tokens you earn.                                                |
| `tornado`        | Tornado         | `tornado`         | 100  | 40          | `gems: 2800 * pow(1.03, level)`    | ascension            | A whirlwind drills straight down the mine.                                          |
| `trailblazer`    | Trailblazer     | `pass-xp`         | 50   | 5           | `gems: 1500 * pow(1.05, level)`    |                      | Bonus battle pass XP while mining.                                                  |
| `unbreaking`     | Unbreaking      | `vanilla`         | 10   | 0           | `tokens: 50 * pow(1.5, level)`     |                      | Cosmetic - prison pickaxes never break.                                             |
| `voidbeam`       | Void Beam       | `void-beam`       | 100  | 70          | `gems: 4500 * pow(1.03, level)`    | ascension            | An orbital void beacon sweeps a beam of energy across the mine.                     |
| `voucherfinder`  | Voucher Finder  | `command`         | 500  | 15          | `tokens: 800 * pow(1.01, level)`   |                      | Find booster vouchers.                                                              |
| `zenith`         | Zenith          | `pass-xp`         | 50   | 100         | `gems: 5000 * pow(1.05, level)`    |                      | Pass XP plus a bonus that grows with your daily login streak.                       |



## Example file: enchants/tokenfinder.yml



    # Token Finder enchant. type decides the behaviour; copy this file under a new name to create a new enchant.
    type: currency-finder
    enabled: true
    display-name: "<highlight>Token Finder"
    color: "<highlight>"
    description:
      - "Find tokens while mining."
    icon:
      material: SUNFLOWER
      slot: 9
      model: "appleprison:enchant_tokenfinder"
      custom-model-data: 9639
      bedrock-icon: ""
    max-level: 2500
    required-pickaxe-level: 1
    cost:
      currency: tokens
      formula: "100 * pow(1.0028, level)"
    refund-percent: 50
    # activation chance per block (0-1). Variables: level, ascension, max
    chance: "0.08"
    max-chance: 0.08
    ascension:
      enabled: true
      max: 5
      currency: gems
      cost: "10000 * pow(4, ascension)"
      bonus-per-level: 0.25
    autominer: true
    message: ""
    settings:
      currency: tokens
      amount: "(5 + level * 0.6) * power"
      target: SELF

---

| [← Previous: Discord](Discord.md) | Page 56 of 120 · Enchants | [Next: Customization guides →](Customization-guides.md) |
|:---|:---:|---:|
