| [← Previous: history.yml](File-history-yml.md) | Page 90 of 120 · Default files | [Next: leaderboards.yml →](File-leaderboards-yml.md) |
|:---|:---:|---:|

# Jobs (/jobs). Players join up to max-jobs jobs, earn job XP from that job's activities and level up.
    # xp: activity type -> XP per unit. Types are the quest objective types (MINE_BLOCKS, MINE_BLOCK, EARN, SELL,
    #   ENCHANT_PROCS, USE_BOMB, KILL_BOSS, COLLECT_ROBOTS, PLAYTIME ...). Narrow one down with TYPE|subject, for example
    #   "MINE_BLOCK|diamond_ore": 5 or "ENCHANT_PROCS|explosive": 2 (the more specific entry wins).
    # level-xp: XP needed for the next level. Variable: level (the level being reached).
    # boost: every level adds per-level to the income multiplier of target (a currency, "blocks", "xp" or "procs").
    # rewards.every: {5: [...]} runs at every 5th level, rewards.at: {50: [...]} once. {level} and {job} work in them.
    max-jobs: 2
    # Leaving a job keeps its level (false) or starts it from zero again (true).
    leave-resets-level: false
    levelup-sound: "entity.player.levelup 0.7 1.2"
    menu:
      title: "<dark_gray>Jobs"
    jobs:
      miner:
        display: "<#d4d4d8>Miner"
        icon: {material: IRON_PICKAXE, model: "appleprison:enchant_efficiency", custom-model-data: 9610}
        description: ["<gray>Gets XP for every block mined.", "<gray>Boosts your money income."]
        max-level: 50
        level-xp: "2000 * pow(1.15, level)"
        xp:
          MINE_BLOCKS: 0.1
          "MINE_BLOCK|diamond_ore": 2
        boost: {target: money, per-level: 0.01}
        rewards:
          every:
            5: ["[give] tokens 25000 * {level}"]
          at:
            50: ["[item] harvest-crown", "[broadcast]<gold>{player} mastered the Miner job!"]
      merchant:
        display: "<#86efac>Merchant"
        icon: {material: EMERALD, model: "appleprison:note_money", custom-model-data: 9302}
        description: ["<gray>Gets XP for selling.", "<gray>Boosts your token income."]
        max-level: 50
        level-xp: "5000000 * pow(1.18, level)"
        xp:
          SELL: 1
        boost: {target: tokens, per-level: 0.01}
        rewards:
          every:
            10: ["[give] gems 100 * {level}"]
      demolisher:
        display: "<#fca5a5>Demolisher"
        icon: {material: TNT, model: "appleprison:large_bomb", custom-model-data: 9103}
        description: ["<gray>Gets XP from bombs and blast enchants."]
        max-level: 30
        level-xp: "20 * pow(1.2, level)"
        xp:
          USE_BOMB: 3
          "ENCHANT_PROCS|explosive": 0.5
          "ENCHANT_PROCS|nuke": 25
        boost: {target: blocks, per-level: 0.005}
        rewards:
          every:
            3: ["bomb give {player} small 2"]
      enchanter:
        display: "<#f0abfc>Enchanter"
        icon: {material: ENCHANTED_BOOK, model: "appleprison:enchant_echo", custom-model-data: 9609}
        description: ["<gray>Gets XP whenever an enchant activates.", "<gray>Boosts how often enchants activate."]
        max-level: 40
        level-xp: "500 * pow(1.15, level)"
        xp:
          ENCHANT_PROCS: 1
        boost: {target: procs, per-level: 0.004}
        rewards:
          every:
            10: ["[give] gems 250"]
      engineer:
        display: "<#7dd3fc>Engineer"
        icon: {material: IRON_BLOCK, model: "appleprison:robot_iron", custom-model-data: 9309}
        description: ["<gray>Gets XP from robot income and boss fights."]
        max-level: 30
        level-xp: "1000000 * pow(1.2, level)"
        xp:
          COLLECT_ROBOTS: 1
          KILL_BOSS: 250000
        boost: {target: tokens, per-level: 0.005}
        rewards:
          at:
            15: ["robots givegenerator {player} basic 1"]
            30: ["robots give {player} diamond"]

---

| [← Previous: history.yml](File-history-yml.md) | Page 90 of 120 · Default files | [Next: leaderboards.yml →](File-leaderboards-yml.md) |
|:---|:---:|---:|
