| [← Previous: Permissions](Permissions.md) | Page 6 of 120 · General | [Next: Messages and languages →](Messages-and-languages.md) |
|:---|:---:|---:|

With PlaceholderAPI they are %appleprison\_\<name\>%. Inside ApplePrison text they work even without PlaceholderAPI.

Everything except the General group needs an online player.

## General



| Placeholder                                                                                   | Shows                                     |
|-----------------------------------------------------------------------------------------------|-------------------------------------------|
| `%appleprison_prefix%`                                                                        | Plugin prefix                             |
| `%appleprison_top_<board>_<pos>_<name\|value>%`                                                | Leaderboard entry, e.g. top_tokens_1_name |
| `%appleprison_mine_<mine>_<percent\|remaining\|reset\|name>%`                                    | Public mine info                          |
| `%appleprison_raffle_time%`                                                                   | Time left in the raffle                   |
| `%appleprison_raffle_pot%`                                                                    | Raffle pot                                |
| `%appleprison_pass_season%`                                                                   | Battle pass season                        |
| `%appleprison_milestone_<blocks\|blocks_raw\|lifetime\|cycle\|goal\|target\|percent\|contribution>%` | Server block milestones                   |
| `%appleprison_jackpot_<pot\|pot_raw\|entries\|time\|currency\|last_winner\|last_amount>%`           | Jackpot                                   |
| `%appleprison_random_<lo>_<hi>%`                                                              | Random number                             |
| `%appleprison_calc_<expr>%`                                                                   | Math result                               |
| `%appleprison_round_<n> / floor_<n> / ceil_<n>%`                                              | Rounding                                  |
| `%appleprison_events_active%`                                                                 | Active events                             |



## Currency and multipliers



| Placeholder                                   | Shows                                      |
|-----------------------------------------------|--------------------------------------------|
| `%appleprison_balance_<cur>%`                 | Formatted balance                          |
| `%appleprison_balance_<cur>_raw%`             | Plain number                               |
| `%appleprison_balance_<cur>_commas%`          | With commas                                |
| `%appleprison_balance_<cur>_compact%`         | Short form like 1.2M                       |
| `%appleprison_multiplier_<target>%`           | Total multiplier for money, tokens, xp ... |
| `%appleprison_booster_time_<target>%`         | Personal booster time left                 |
| `%appleprison_boosters_global_time_<target>%` | Global booster time                        |
| `%appleprison_boosters_server_time_<target>%` | Server booster time                        |
| `%appleprison_value_<cur>%`                   | Pickaxe value                              |



## Ranks, prestige, rebirth



| Placeholder                           | Shows                     |
|---------------------------------------|---------------------------|
| `%appleprison_rank%`                  | Rank display              |
| `%appleprison_rank_id%`               | Rank id                   |
| `%appleprison_rank_next%`             | Next rank                 |
| `%appleprison_rankup_cost%`           | Cost of the next rank     |
| `%appleprison_rankup_progress%`       | Percent to next rank      |
| `%appleprison_rankup_bar%`            | Progress bar              |
| `%appleprison_prestige%`              | Prestige                  |
| `%appleprison_prestige_max%`          | Max prestige              |
| `%appleprison_prestige_id_formatted%` | Formatted prestige number |
| `%appleprison_prestige_display%`      | Prestige tag              |
| `%appleprison_prestige_progress_bar%` | Prestige bar              |
| `%appleprison_rebirth%`               | Rebirth                   |
| `%appleprison_rebirth_id_formatted%`  | Formatted rebirth         |
| `%appleprison_rebirth_display%`       | Rebirth tag               |



## Mining stats



| Placeholder                                        | Shows               |
|----------------------------------------------------|---------------------|
| `%appleprison_blocks%`                             | Blocks mined        |
| `%appleprison_blocks_compact%`                     | Short form          |
| `%appleprison_blocks_session%`                     | This session        |
| `%appleprison_bpm%`                                | Blocks per minute   |
| `%appleprison_bps%`                                | Blocks per second   |
| `%appleprison_playtime%`                           | Playtime            |
| `%appleprison_playtime_hours_minutes%`             | Playtime as h m     |
| `%appleprison_autosell%`                           | Autosell on or off  |
| `%appleprison_backpack_used%`                      | Backpack used       |
| `%appleprison_backpack_capacity%`                  | Backpack size       |
| `%appleprison_mine_name%`                          | Mine you are in     |
| `%appleprison_autominer_time%`                     | Autominer time left |
| `%appleprison_autominer_blocks_mined[_formatted]%` | Autominer blocks    |
| `%appleprison_autominer_money_earned[_formatted]%` | Autominer money     |



## Pickaxe and enchants



| Placeholder                                      | Shows                  |
|--------------------------------------------------|------------------------|
| `%appleprison_pickaxe_level%`                    | Level                  |
| `%appleprison_pickaxe_xp%`                       | XP                     |
| `%appleprison_pickaxe_xp_needed%`                | XP needed              |
| `%appleprison_pickaxe_blocks%`                   | Blocks on this pickaxe |
| `%appleprison_pickaxe_skin_modeldata%`           | Skin model data        |
| `%appleprison_pickaxe_skin_multiplier_<target>%` | Skin multiplier        |
| `%appleprison_pickaxe_enchant_<id>%`             | Enchant level          |
| `%appleprison_enchants_owned%`                   | Number of enchants     |
| `%appleprison_enchant_cost_<id>%`                | Next level cost        |
| `%appleprison_enchant_max_affordable_<id>%`      | Levels you can afford  |
| `%appleprison_enchant_currency_<id>%`            | Cost currency          |
| `%appleprison_enchant_blocks_left_<id>%`         | Blocks to next proc    |
| `%appleprison_enchant_level_<id>%`               | Enchant level          |



## Gang



| Placeholder                      | Shows        |
|----------------------------------|--------------|
| `%appleprison_gang / gang_name%` | Gang name    |
| `%appleprison_gang_tag%`         | Tag          |
| `%appleprison_gang_colored_tag%` | Coloured tag |
| `%appleprison_gang_role%`        | Your role    |
| `%appleprison_gang_value%`       | Value        |
| `%appleprison_gang_level%`       | Level        |
| `%appleprison_gang_xp%`          | XP           |
| `%appleprison_gang_required_xp%` | XP needed    |
| `%appleprison_gang_kills%`       | Kills        |
| `%appleprison_gang_deaths%`      | Deaths       |
| `%appleprison_gang_bounty%`      | Bounty       |
| `%appleprison_gang_top%`         | Top position |
| `%appleprison_gang_allies%`      | Allies       |
| `%appleprison_gang_rivals%`      | Rivals       |
| `%appleprison_gang_members%`     | Members      |
| `%appleprison_gang_members_max%` | Max members  |



## Private mine



| Placeholder                             | Shows              |
|-----------------------------------------|--------------------|
| `%appleprison_pmine_has%`               | Has a private mine |
| `%appleprison_pmine_size%`              | Size               |
| `%appleprison_pmine_tier%`              | Tier               |
| `%appleprison_pmine_tax%`               | Tax %              |
| `%appleprison_pmine_entry_fee%`         | Entry fee          |
| `%appleprison_pmine_unclaimed%`         | Unclaimed tax      |
| `%appleprison_pmine_open%`              | Open to public     |
| `%appleprison_pmine_name%`              | Name               |
| `%appleprison_pmine_blocks_mined%`      | Blocks mined       |
| `%appleprison_pmine_blocks_remaining%`  | Blocks left        |
| `%appleprison_pmine_blocks_total%`      | Total blocks       |
| `%appleprison_pmine_percent_mined%`     | Percent mined      |
| `%appleprison_pmine_percent_remaining%` | Percent left       |



## Pets, armor, robots



| Placeholder                       | Shows               |
|-----------------------------------|---------------------|
| `%appleprison_pet / pet_name%`    | Equipped pet        |
| `%appleprison_pet_rarity%`        | Rarity              |
| `%appleprison_pet_level%`         | Level               |
| `%appleprison_pet_prestige%`      | Prestige            |
| `%appleprison_pet_bonuses%`       | Bonuses             |
| `%appleprison_armor_set%`         | Armor set id        |
| `%appleprison_armor_set_display%` | Set name            |
| `%appleprison_armor_multiplier%`  | Armor multiplier    |
| `%appleprison_armor_pieces%`      | Pieces worn         |
| `%appleprison_robots_count%`      | Robots              |
| `%appleprison_robots_slots%`      | Robot slots         |
| `%appleprison_robots_pending%`    | Uncollected rewards |



## Quests, jobs, casino



| Placeholder                          | Shows          |
|--------------------------------------|----------------|
| `%appleprison_quests_completed%`     | Done           |
| `%appleprison_quests_total%`         | Total          |
| `%appleprison_quests_claimable%`     | Ready to claim |
| `%appleprison_jobs_active%`          | Active jobs    |
| `%appleprison_jobs_max%`             | Max jobs       |
| `%appleprison_jobs_level_<job>%`     | Job level      |
| `%appleprison_jobs_boost_<job>%`     | Job boost      |
| `%appleprison_coinflip_wins%`        | Wins           |
| `%appleprison_coinflip_losses%`      | Losses         |
| `%appleprison_coinflip_winrate%`     | Win rate       |
| `%appleprison_coinflip_streak%`      | Streak         |
| `%appleprison_coinflip_best_streak%` | Best streak    |
| `%appleprison_coinflip_open%`        | Open coinflips |



## Progress and perks



| Placeholder                           | Shows             |
|---------------------------------------|-------------------|
| `%appleprison_ascension_perks%`       | Perks owned       |
| `%appleprison_ascension_artifacts%`   | Artifacts         |
| `%appleprison_ascension_robot_slots%` | Extra robot slots |
| `%appleprison_ascension_pet_mult%`    | Pet multiplier    |
| `%appleprison_ascension_level_<id>%`  | Perk level        |
| `%appleprison_pass_tier%`             | Battle pass tier  |
| `%appleprison_daily_streak%`          | Daily streak      |
| `%appleprison_momentum%`              | Momentum          |
| `%appleprison_momentum_raw%`          | Raw value         |
| `%appleprison_momentum_tier%`         | Tier              |
| `%appleprison_momentum_progress%`     | Progress          |
| `%appleprison_momentum_multiplier%`   | Multiplier        |
| `%appleprison_has_permission_<node>%` | true or false     |



Text for empty values (no gang, empty top slot) is set in `config.yml` under `placeholders:`.

---

| [← Previous: Permissions](Permissions.md) | Page 6 of 120 · General | [Next: Messages and languages →](Messages-and-languages.md) |
|:---|:---:|---:|
