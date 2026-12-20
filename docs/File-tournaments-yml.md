| [← Previous: sockets.yml](File-sockets-yml.md) | Page 116 of 120 · Default files | [Next: trade.yml →](File-trade-yml.md) |
|:---|:---:|---:|

# ═══════════════════════════════════════════════════════════════════════════
    # ApplePrison — Mining Tournaments Configuration
    # ═══════════════════════════════════════════════════════════════════════════
    # Supports custom tournaments, interval timers ("30m", "1h"), and exact
    # real-world timezone schedules (e.g., America/New_York for EST/EDT).
    # ═══════════════════════════════════════════════════════════════════════════

    menu:
      use-dialog: true

    scheduler:
      enabled: true
      # Modes: INTERVAL (every interval), SCHEDULE (exact times in timezone), BOTH
      mode: INTERVAL
      # Interval between tournaments when mode is INTERVAL or BOTH (e.g. "30m", "1h", "2h")
      interval: "1h"
      # Default tournament duration (e.g. "15m", "30m", "1h")
      duration: "30m"
      min-players: 1
      # Timezone for SCHEDULE mode (e.g. "America/New_York" for EST/EDT, "UTC", "Europe/London")
      timezone: "America/New_York"
      # Exact 24-hour HH:mm times in the timezone above (used when mode is SCHEDULE or BOTH)
      times:
        - "00:00"
        - "04:00"
        - "08:00"
        - "12:00"
        - "16:00"
        - "20:00"

    announcements:
      # Broadcast remaining time reminders in chat
      intervals:
        - "15m"
        - "5m"
        - "1m"
        - "10s"

    bossbar:
      enabled: true
      color: YELLOW
      style: SEGMENTED_10
      title: "&#FFD000⚔ {type} Tournament &8• &f{time} &8• &7Rank: &#5DDCFF#{rank} &8(&f{score}&8)"

    # Define any number of custom tournaments below!
    # Objectives: BLOCKS_MINED, TOKENS_EARNED, CURRENCY_EARNED, BOSS_DAMAGE, HIGHEST_COMBO
    tournaments:
      blocks-mined:
        enabled: true
        objective: BLOCKS_MINED
        display-name: "Blocks Mined"
        description: "Mine as many blocks as possible before time runs out!"
        icon: DIAMOND_PICKAXE
        duration: "30m"
        # Optional filters for BLOCKS_MINED:
        # mine: "A"
        # materials: [EMERALD_ORE, EMERALD_BLOCK]
        rewards:
          1:
            currencies:
              tokens: 250000
              gems: 150
            commands: []
          2:
            currencies:
              tokens: 150000
              gems: 75
            commands: []
          3:
            currencies:
              tokens: 75000
              gems: 35
            commands: []
        participation-reward:
          min-score: 100
          currencies:
            tokens: 10000

      tokens-earned:
        enabled: true
        objective: TOKENS_EARNED
        currency: tokens
        display-name: "Tokens Earned"
        description: "Earn the most Tokens from mining & enchants!"
        icon: SUNFLOWER
        duration: "30m"
        rewards:
          1:
            currencies:
              tokens: 350000
              gems: 200
          2:
            currencies:
              tokens: 200000
              gems: 100
          3:
            currencies:
              tokens: 100000
              gems: 50
        participation-reward:
          min-score: 1000
          currencies:
            tokens: 15000

      boss-damage:
        enabled: true
        objective: BOSS_DAMAGE
        display-name: "Boss Damage"
        description: "Deal the highest total damage to Prison Bosses!"
        icon: NETHERITE_SWORD
        duration: "30m"
        rewards:
          1:
            currencies:
              tokens: 300000
              gems: 250
          2:
            currencies:
              tokens: 175000
              gems: 125
          3:
            currencies:
              tokens: 90000
              gems: 60
        participation-reward:
          min-score: 50
          currencies:
            tokens: 15000

      highest-combo:
        enabled: true
        objective: HIGHEST_COMBO
        display-name: "Highest Combo"
        description: "Reach the highest mining momentum combo!"
        icon: BLAZE_POWDER
        duration: "15m"
        rewards:
          1:
            currencies:
              tokens: 250000
              gems: 150
          2:
            currencies:
              tokens: 150000
              gems: 75
          3:
            currencies:
              tokens: 75000
              gems: 35
        participation-reward:
          min-score: 2
          currencies:
            tokens: 10000

---

| [← Previous: sockets.yml](File-sockets-yml.md) | Page 116 of 120 · Default files | [Next: trade.yml →](File-trade-yml.md) |
|:---|:---:|---:|
