| [← Previous: armor.yml](File-armor-yml.md) | Page 73 of 120 · Default files | [Next: autominer.yml →](File-autominer-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison — Rebirth Ascension Perks & Artifacts (/ascension)
    # ==============================================================================
    # Permanent meta-progression unlocked on Rebirth!
    # Supported effects:
    #   MULTIPLIER    - Permanent multiplier for target (tokens, gems, money/sell, procs, blocks, xp, all)
    #   ROBOT_SLOTS   - Extra Robot slots per level
    #   PET_BONUS     - Multiplies all active Pet bonuses (e.g. 0.15 = +15% pet strength per level)
    #   AUTO_RANKUP   - Permanently unlocks and enables Auto-Rankup
    #   AUTO_PRESTIGE - Permanently unlocks and enables Auto-Prestige
    #   COMMAND       - Runs custom console commands on purchase/upgrade ({player}, {level}, {id})

    perks:
      token-mastery:
        display: "&#FFD000Token Mastery"
        description: "+10% permanent Token multiplier per level."
        icon: SUNFLOWER
        effect: MULTIPLIER
        target: tokens
        per-level: 0.10
        max-level: 10
        min-rebirth: 1
        currency: gems
        base-cost: 500
        cost-scale: 1.6

      sell-fortune:
        display: "&#80FF00Sell Fortune"
        description: "+12% permanent Sell / Money multiplier per level."
        icon: GOLD_INGOT
        effect: MULTIPLIER
        target: money
        per-level: 0.12
        max-level: 10
        min-rebirth: 1
        currency: gems
        base-cost: 500
        cost-scale: 1.6

      robot-architect:
        display: "&#00E5FFRobot Architect"
        description: "+1 permanent Robot slot per level."
        icon: IRON_BLOCK
        effect: ROBOT_SLOTS
        per-level: 1
        max-level: 5
        min-rebirth: 1
        currency: gems
        base-cost: 1500
        cost-scale: 2.0

      pet-whisperer:
        display: "&#FF8A00Pet Whisperer"
        description: "+15% stronger active Pet bonuses per level."
        icon: BONE
        effect: PET_BONUS
        per-level: 0.15
        max-level: 5
        min-rebirth: 2
        currency: gems
        base-cost: 1200
        cost-scale: 1.8

      enchant-overclock:
        display: "&#B36BFFEnchant Overclock"
        description: "+5% permanent Enchant proc chance per level."
        icon: ENCHANTED_BOOK
        effect: MULTIPLIER
        target: procs
        per-level: 0.05
        max-level: 5
        min-rebirth: 2
        currency: gems
        base-cost: 2000
        cost-scale: 2.0

    artifacts:
      auto-rankup-core:
        display: "&#80FF00Auto-Rankup Core"
        description: "Permanently unlocks automatic Rankups."
        icon: REDSTONE_BLOCK
        effect: AUTO_RANKUP
        min-rebirth: 1
        currency: gems
        base-cost: 1000

      auto-prestige-core:
        display: "&#00E5FFAuto-Prestige Core"
        description: "Permanently unlocks automatic Prestiges."
        icon: BEACON
        effect: AUTO_PRESTIGE
        min-rebirth: 2
        currency: gems
        base-cost: 2500

      crown-of-ascension:
        display: "&#FFD000Crown of Ascension"
        description: "Mythic relic granting +25% to ALL multipliers permanently."
        icon: NETHER_STAR
        effect: MULTIPLIER
        target: all
        per-level: 0.25
        min-rebirth: 3
        currency: gems
        base-cost: 10000

---

| [← Previous: armor.yml](File-armor-yml.md) | Page 73 of 120 · Default files | [Next: autominer.yml →](File-autominer-yml.md) |
|:---|:---:|---:|
