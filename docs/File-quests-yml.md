| [← Previous: privatemines.yml](File-privatemines-yml.md) | Page 106 of 120 · Default files | [Next: raffle.yml →](File-raffle-yml.md) |
|:---|:---:|---:|

# Quests (more files with a "quests:" section can go in plugins/ApplePrison/quests/).
    # type: MINE_BLOCKS, MINE_BLOCK (filter = block), EARN (filter = currency), SELL (filter = currency), RANKUP, PRESTIGE,
    #   REBIRTH, ENCHANT_PROCS (filter = enchant id), USE_BOMB (filter = bomb id), KILL_BOSS (filter = boss id),
    #   COLLECT_ROBOTS (filter = currency), PLAYTIME (minutes), PICKAXE_LEVEL (reach a level),
    #   KILL_MOB (filter = entity type), FISH (filter = caught item material), CRAFT (filter = result material),
    #   SMELT (filter = smelted item material), CHAT (filter = substring), or any type an addon fires.
    # period: DAILY, WEEKLY, MONTHLY or ONCE.
    # levels: N makes a quest repeat with a bigger goal each level; amount may use {level}: "1000 * level".
    #   rewards run for every level, level-rewards: {3: [...]} replaces them for one level. {level} works in rewards.
    # requires: <quest id> keeps a quest locked until that quest is done (chains).
    # icon: a material, or a section {material, model, custom-model-data} for a resource pack icon.
    # auto-claim: true gives rewards immediately; false requires claiming via /quests claim or the GUI.
    timezone: UTC
    auto-claim: true
    completion-sound: "ui.toast.challenge_complete 0.8 1.3"
    levelup-sound: "entity.player.levelup 0.8 1.4"
    quests:
      daily-miner:
        display: "<yellow>Daily Miner"
        icon: IRON_PICKAXE
        description: ["<gray>Mine 25,000 blocks today."]
        type: MINE_BLOCKS
        amount: 25000
        period: DAILY
        rewards: ["tokens give {player} 50000"]
      diamond-digger:
        display: "<aqua>Diamond Digger"
        icon: DIAMOND_ORE
        description: ["<gray>Mine 2,000 diamond ore today."]
        type: MINE_BLOCK
        filter: diamond_ore
        amount: 2000
        period: DAILY
        rewards: ["gems give {player} 100"]
      token-hunter:
        display: "<yellow>Token Hunter"
        icon: SUNFLOWER
        description: ["<gray>Earn 1,000,000 tokens this week."]
        type: EARN
        filter: tokens
        amount: 1000000
        period: WEEKLY
        rewards: ["gems give {player} 500", "multiplier booster {player} tokens 2 30m"]
      climber:
        display: "<green>Climber"
        icon: LADDER
        description: ["<gray>Rank up 10 times this week."]
        type: RANKUP
        amount: 10
        period: WEEKLY
        rewards: ["money give {player} 10000000"]
      explosive-expert:
        display: "<red>Explosive Expert"
        icon: TNT
        description: ["<gray>Make Explosive activate 500 times."]
        type: ENCHANT_PROCS
        filter: explosive
        amount: 500
        period: ONCE
        rewards: ["bomb give {player} large 3"]
      first-prestige:
        display: "<gold>Fresh Start"
        icon: NETHER_STAR
        description: ["<gray>Prestige for the first time."]
        type: PRESTIGE
        amount: 1
        period: ONCE
        rewards: ["gems give {player} 250"]
      master-miner:
        display: "<gradient:#ffd34d:#ff6a00>Master Miner"
        icon: {material: DIAMOND_PICKAXE, model: "appleprison:enchant_efficiency", custom-model-data: 9610}
        description: ["<gray>Mine more and more blocks, level by level."]
        type: MINE_BLOCKS
        amount: "100000 * level"
        levels: 5
        period: ONCE
        rewards: ["tokens give {player} {level}00000"]
        level-rewards:
          5: ["[item] harvest-crown", "[broadcast]<gold>{player} became a Master Miner!"]
      seller:
        display: "<green>Merchant's Week"
        icon: EMERALD
        description: ["<gray>Sell blocks for money this week."]
        type: SELL
        filter: money
        amount: 50000000
        period: WEEKLY
        rewards: ["gems give {player} 300"]
      demolisher:
        display: "<red>Demolisher"
        icon: {material: FIRE_CHARGE, model: "appleprison:small_bomb", custom-model-data: 9102}
        description: ["<gray>Throw 20 bombs today."]
        type: USE_BOMB
        amount: 20
        period: DAILY
        rewards: ["bomb give {player} small 5"]
      boss-hunter:
        display: "<dark_red>Boss Hunter"
        icon: ZOMBIE_HEAD
        description: ["<gray>Help defeat 3 world bosses this month."]
        type: KILL_BOSS
        amount: 3
        period: MONTHLY
        rewards: ["[item] crimson-plate"]
      engineer:
        display: "<aqua>Engineer"
        icon: {material: IRON_BLOCK, model: "appleprison:robot_iron", custom-model-data: 9309}
        description: ["<gray>Collect 1,000,000 tokens from your robots.", "<dark_gray>Unlocks after Fresh Start."]
        type: COLLECT_ROBOTS
        filter: tokens
        amount: 1000000
        period: ONCE
        requires: first-prestige
        rewards: ["robots givegenerator {player} basic 1"]
      dedicated:
        display: "<light_purple>Dedicated"
        icon: CLOCK
        description: ["<gray>Play 60 minutes today."]
        type: PLAYTIME
        amount: 60
        period: DAILY
        rewards: ["[give] tokens 25000"]

      # --- Expanded Daily Quests ---
      daily_blocks:
        display: "<yellow>Daily Grind"
        icon: NETHERITE_PICKAXE
        description: ["<gray>Mine 25,000 blocks today."]
        type: MINE_BLOCKS
        amount: 25000
        period: DAILY
        rewards: ["[give] tokens 75000", "[give] gems 50"]
      daily_enchants:
        display: "<aqua>Enchant Surge"
        icon: ENCHANTED_BOOK
        description: ["<gray>Trigger 200 pickaxe enchant procs today."]
        type: ENCHANT_PROCS
        amount: 200
        period: DAILY
        rewards: ["[give] tokens 60000", "[give] gems 75"]
      daily_bombs:
        display: "<red>Blast Shift"
        icon: GUNPOWDER
        description: ["<gray>Use 10 mine bombs today."]
        type: USE_BOMB
        amount: 10
        period: DAILY
        rewards: ["bomb give {player} small 3", "[give] gems 60"]
      daily_sell:
        display: "<green>Daily Haul"
        icon: GOLD_INGOT
        description: ["<gray>Sell 5,000,000 worth of blocks today."]
        type: SELL
        filter: money
        amount: 5000000
        period: DAILY
        rewards: ["[give] money 2500000", "[give] tokens 50000"]
      daily_playtime:
        display: "<light_purple>Active Miner"
        icon: RECOVERY_COMPASS
        description: ["<gray>Play for 45 minutes today."]
        type: PLAYTIME
        amount: 45
        period: DAILY
        rewards: ["[give] tokens 40000", "[give] gems 40"]
      daily_boss:
        display: "<dark_red>Daily Slayer"
        icon: IRON_SWORD
        description: ["<gray>Help defeat 1 world boss today."]
        type: KILL_BOSS
        amount: 1
        period: DAILY
        rewards: ["[give] gems 125", "bomb give {player} medium 1"]

      # --- Expanded Weekly Quests ---
      weekly_blocks:
        display: "<gold>Weekly Excavator"
        icon: GOLDEN_PICKAXE
        description: ["<gray>Mine 250,000 blocks this week."]
        type: MINE_BLOCKS
        amount: 250000
        period: WEEKLY
        rewards: ["[give] tokens 500000", "[give] gems 350"]
      weekly_enchants:
        display: "<aqua>Arcane Overdrive"
        icon: EXPERIENCE_BOTTLE
        description: ["<gray>Trigger 2,500 pickaxe enchant procs this week."]
        type: ENCHANT_PROCS
        amount: 2500
        period: WEEKLY
        rewards: ["[give] tokens 400000", "[give] gems 400"]
      weekly_prestiges:
        display: "<gold>Prestige Rush"
        icon: NETHER_STAR
        description: ["<gray>Prestige 25 times this week."]
        type: PRESTIGE
        amount: 25
        period: WEEKLY
        rewards: ["[give] gems 600", "multiplier booster {player} tokens 2 30m"]
      weekly_bosses:
        display: "<dark_red>Boss Executioner"
        icon: DIAMOND_SWORD
        description: ["<gray>Help defeat 10 world bosses this week."]
        type: KILL_BOSS
        amount: 10
        period: WEEKLY
        rewards: ["[give] gems 750", "bomb give {player} large 2"]
      weekly_robots:
        display: "<aqua>Automation Lead"
        icon: REDSTONE_BLOCK
        description: ["<gray>Collect from your robots 50 times this week."]
        type: COLLECT_ROBOTS
        amount: 50
        period: WEEKLY
        rewards: ["[give] tokens 350000", "robots givegenerator {player} basic 1"]
      weekly_bombs:
        display: "<red>Demolition Week"
        icon: TNT
        description: ["<gray>Use 75 mine bombs this week."]
        type: USE_BOMB
        amount: 75
        period: WEEKLY
        rewards: ["bomb give {player} large 3", "[give] gems 350"]

      # --- Expanded Monthly Quests ---
      monthly_blocks:
        display: "<gradient:#ffd34d:#ff6a00>Monthly Titan"
        icon: BEACON
        description: ["<gray>Mine 2,000,000 blocks this month."]
        type: MINE_BLOCKS
        amount: 2000000
        period: MONTHLY
        rewards: ["[give] tokens 3000000", "[give] gems 2000", "multiplier booster {player} tokens 2 1h"]
      monthly_prestiges:
        display: "<gold>Ascension Master"
        icon: END_CRYSTAL
        description: ["<gray>Prestige 150 times this month."]
        type: PRESTIGE
        amount: 150
        period: MONTHLY
        rewards: ["[give] gems 3000", "bomb give {player} large 5"]
      monthly_rebirths:
        display: "<light_purple>Reborn Legend"
        icon: DRAGON_EGG
        description: ["<gray>Complete 1 rebirth this month."]
        type: REBIRTH
        amount: 1
        period: MONTHLY
        rewards: ["[give] gems 5000", "[give] tokens 5000000"]
      monthly_bosses:
        display: "<dark_red>Apex Hunter"
        icon: NETHERITE_SWORD
        description: ["<gray>Help defeat 50 world bosses this month."]
        type: KILL_BOSS
        amount: 50
        period: MONTHLY
        rewards: ["[give] gems 3500", "[item] crimson-plate"]
      monthly_pickaxe:
        display: "<aqua>Master Crafter"
        icon: ANVIL
        description: ["<gray>Reach pickaxe level 50 this month."]
        type: PICKAXE_LEVEL
        amount: 50
        period: MONTHLY
        rewards: ["[give] tokens 2500000", "[give] gems 2500"]

---

| [← Previous: privatemines.yml](File-privatemines-yml.md) | Page 106 of 120 · Default files | [Next: raffle.yml →](File-raffle-yml.md) |
|:---|:---:|---:|
