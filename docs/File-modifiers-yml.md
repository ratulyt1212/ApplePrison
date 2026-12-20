| [← Previous: mining.yml](File-mining-yml.md) | Page 97 of 120 · Default files | [Next: momentum.yml →](File-momentum-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison - Daily Mine Modifiers (/modifiers)
    # Every day at reset-time a few modifiers are drawn from the pool below and announced.
    # The pick survives restarts and only changes at the next reset (or via /modifiers reroll|set|clear).
    # ==============================================================================

    # How many modifiers are active per day (drawn by weight, never the same one twice).
    count: 3

    # When the day flips, as HH:mm, in the timezone below.
    reset-time: "00:00"
    # "server" uses the machine's timezone, or any zone id such as "Europe/Berlin" or "America/New_York".
    timezone: "server"

    # Show today's modifiers to players a few seconds after they join.
    join-message: true

    # Broadcast + title + sound when a new set is drawn.
    announce:
      enabled: true
      sound: "ui.toast.challenge_complete 0.7 1.2"

    # ------------------------------------------------------------------------------
    # The pool. Every entry has:
    #   type:        price | price-penalty | multiplier | enchant-proc | xp | currency-per-block
    #   name, description (lines), icon (material), weight (higher = picked more often, 0 = never drawn)
    #   Optional filters:  mines: [mine names]   private-mines-only: true   public-mines-only: true
    #     (a price modifier with any filter does not apply to selling outside a mine)
    #
    #   price / price-penalty:  multiplier (sell price factor, below 1 = pays less), materials
    #   multiplier:             target (money, tokens, gems, blocks, procs, xp, pet_xp), multiplier
    #                           Only works while the player stands in a (matching) mine.
    #   enchant-proc:           multiplier on the "procs" target (enchant proc chance)
    #   xp:                     multiplier on the "xp" target (pickaxe xp)
    #   currency-per-block:     currency, amount (paid per matching block mined), materials
    #
    #   materials: exact names (DIAMOND_ORE) or the groups ALL, ORES (every *_ORE + ancient debris),
    #              DEEPSLATE (every deepslate block). Leave it out to match every block.
    #              Selling a backpack sells drop items (e.g. DIAMOND), so list those too if your ores drop items.
    # ------------------------------------------------------------------------------
    pool:
      deepslate-day:
        type: price
        name: "&#7A8CFFDeepslate Day"
        description:
          - "&7Only deepslate pays double today."
          - "&8┃ &fDeepslate blocks sell for &#80FF002x"
        icon: DEEPSLATE
        weight: 10
        materials: [DEEPSLATE]
        multiplier: 2.0

      ore-rush:
        type: price
        name: "&#FFD000Ore Rush"
        description:
          - "&7The traders are buying every ore."
          - "&8┃ &fOres sell for &#80FF001.5x"
        icon: GOLD_ORE
        weight: 10
        materials: [ORES, DIAMOND, EMERALD, GOLD_INGOT, IRON_INGOT, RAW_GOLD, RAW_IRON, RAW_COPPER, COAL, LAPIS_LAZULI, REDSTONE]
        multiplier: 1.5

      copper-craze:
        type: price
        name: "&#FF8A5BCopper Craze"
        description:
          - "&7Someone in town is building a roof."
          - "&8┃ &fCopper sells for &#80FF003x"
        icon: COPPER_ORE
        weight: 6
        materials: [COPPER_ORE, DEEPSLATE_COPPER_ORE, RAW_COPPER, COPPER_BLOCK]
        multiplier: 3.0

      stone-slump:
        type: price-penalty
        name: "&#9AA0A6Stone Slump"
        description:
          - "&7The market is flooded with stone."
          - "&8┃ &fStone and cobblestone sell for &#FF6B6B0.6x"
        icon: COBBLESTONE
        weight: 6
        materials: [STONE, COBBLESTONE, ANDESITE, DIORITE, GRANITE]
        multiplier: 0.6

      golden-hour:
        type: multiplier
        name: "&#FFC94DGolden Hour"
        description:
          - "&7Public mines are paying out."
          - "&8┃ &fMoney &#80FF00+25% &7in public mines"
        icon: GOLD_INGOT
        weight: 8
        target: money
        multiplier: 1.25
        public-mines-only: true

      home-turf:
        type: multiplier
        name: "&#80FF00Home Turf"
        description:
          - "&7There is no place like your own mine."
          - "&8┃ &fMoney &#80FF00+40% &7in private mines"
        icon: OAK_DOOR
        weight: 5
        target: money
        multiplier: 1.4
        private-mines-only: true

      token-storm:
        type: multiplier
        name: "&#C77DFFToken Storm"
        description:
          - "&7Tokens are raining from the ceiling."
          - "&8┃ &fTokens &#80FF00+50% &7while mining"
        icon: SUNFLOWER
        weight: 7
        target: tokens
        multiplier: 1.5

      gem-glimmer:
        type: currency-per-block
        name: "&#5DDCFFGem Glimmer"
        description:
          - "&7Ores sparkle a little brighter."
          - "&8┃ &f+&#5DDCFF0.05 gems &7per ore mined"
        icon: AMETHYST_SHARD
        weight: 6
        currency: gems
        amount: 0.05
        materials: [ORES]

      lucky-picks:
        type: enchant-proc
        name: "&#FF5FA2Lucky Picks"
        description:
          - "&7Your enchants feel restless."
          - "&8┃ &fEnchant proc chance &#80FF00+30%"
        icon: RABBIT_FOOT
        weight: 7
        multiplier: 1.3

      scholar-day:
        type: xp
        name: "&#4DFFB8Scholar's Day"
        description:
          - "&7Every swing teaches you something."
          - "&8┃ &fPickaxe XP &#80FF002x"
        icon: EXPERIENCE_BOTTLE
        weight: 6
        multiplier: 2.0

      pet-party:
        type: multiplier
        name: "&#FFB86BPet Party"
        description:
          - "&7Your pets are in a great mood."
          - "&8┃ &fPet XP &#80FF002x &7while mining"
        icon: BONE
        weight: 5
        target: pet_xp
        multiplier: 2.0

      block-frenzy:
        type: multiplier
        name: "&#FF8A00Block Frenzy"
        description:
          - "&7Every block counts a little more."
          - "&8┃ &fBlocks counted &#80FF00+25%"
        icon: IRON_PICKAXE
        weight: 5
        target: blocks
        multiplier: 1.25

---

| [← Previous: mining.yml](File-mining-yml.md) | Page 97 of 120 · Default files | [Next: momentum.yml →](File-momentum-yml.md) |
|:---|:---:|---:|
