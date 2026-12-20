| [← Previous: menu.yml](File-menu-yml.md) | Page 93 of 120 · Default files | [Next: mineboss.yml →](File-mineboss-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison — Global Block Milestones & Community Goals (/milestones)
    # ==============================================================================
    # Server-wide mining milestones that automatically trigger Frenzy Events,
    # World Boss Raids, Key-All commands, currency payouts, and top-contributor rewards.
    # You can add, edit, or remove any goal below!

    auto-reset-cycle: true
    cycle-scale: 1.25
    save-interval-seconds: 30

    bossbar:
      enabled: true
      color: PURPLE
      style: SEGMENTED_10
      title: "&#FF8A00Community Goal: {goal} &8• &f{blocks}/{target} &7({percent}%)"

    goals:
      first-spark:
        display: "&#FFD000First Spark"
        description: "Mine 250,000 blocks together to trigger a Token Rush!"
        icon: SUNFLOWER
        target: 250000
        trigger-event: "token-rush"
        event-duration: 900
        min-contribution: 0
        rewards:
          tokens: 25000
        commands:
          - "broadcast &e[Milestones] &fEveryone received 25,000 Tokens + 15m Token Rush!"
        top-rewards:
          1:
            - "gems give {player} 500"
          2:
            - "gems give {player} 250"
          3:
            - "gems give {player} 100"
        broadcast: "&#FF8A00[Milestones] &fCommunity Goal {goal} &freached ({blocks} blocks)! Top miner: &#00E5FF{top1}"
        sound: UI_TOAST_CHALLENGE_COMPLETE

      gem-eruption:
        display: "&#00E5FFGem Eruption"
        description: "Mine 1,000,000 blocks together to trigger Gem Shower + Key-All!"
        icon: EMERALD
        target: 1000000
        trigger-event: "gem-shower"
        event-duration: 1200
        min-contribution: 100
        rewards:
          gems: 250
          tokens: 75000
        commands: []
        top-rewards:
          1:
            - "gems give {player} 1500"
          2:
            - "gems give {player} 750"
          3:
            - "gems give {player} 400"
        broadcast: "&#00E5FF[Milestones] &fCommunity Goal {goal} &freached ({blocks} blocks)! Gem Shower activated!"
        sound: ENTITY_ENDER_DRAGON_GROWL

      boss-awakening:
        display: "&#FF6B6BBoss Awakening"
        description: "Mine 5,000,000 blocks together to summon The Rotten King & Harvest Festival!"
        icon: ZOMBIE_HEAD
        target: 5000000
        trigger-event: "harvest-festival"
        event-duration: 1800
        trigger-boss: "rotten-king"
        min-contribution: 500
        rewards:
          gems: 1000
          tokens: 250000
        commands: []
        top-rewards:
          1:
            - "gems give {player} 5000"
          2:
            - "gems give {player} 2500"
          3:
            - "gems give {player} 1250"
        broadcast: "&#FF6B6B[Milestones] &fCommunity Goal {goal} &freached ({blocks} blocks)! World Boss summoned!"
        sound: ENTITY_WITHER_SPAWN

      mega-frenzy:
        display: "&#B36BFFMega Frenzy"
        description: "Mine 10,000,000 blocks together for massive server-wide rewards!"
        icon: NETHER_STAR
        target: 10000000
        trigger-event: "token-rush"
        event-duration: 3600
        min-contribution: 1000
        rewards:
          gems: 2500
          tokens: 1000000
        commands: []
        top-rewards:
          1:
            - "gems give {player} 10000"
          2:
            - "gems give {player} 5000"
          3:
            - "gems give {player} 2500"
        broadcast: "&#B36BFF[Milestones] &fMEGA GOAL {goal} &freached ({blocks} blocks)! 1-Hour Token Rush active!"
        sound: UI_TOAST_CHALLENGE_COMPLETE

---

| [← Previous: menu.yml](File-menu-yml.md) | Page 93 of 120 · Default files | [Next: mineboss.yml →](File-mineboss-yml.md) |
|:---|:---:|---:|
