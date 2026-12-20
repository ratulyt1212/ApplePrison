| [← Previous: mines.yml](File-mines-yml.md) | Page 96 of 120 · Default files | [Next: modifiers.yml →](File-modifiers-yml.md) |
|:---|:---:|---:|

# Mining, selling, autosell and backpack.
    # Only allow mining in mines with a prison pickaxe.
    require-prison-pickaxe: false
    # Creative players break blocks normally (no rewards).
    ignore-creative: true
    # Minimum milliseconds between two enchant messages for one player.
    enchant-message-cooldown-ms: 250

    sell:
      currency: money
      sound: "entity.experience_orb.pickup 0.6 1.6"
      # Autosell action bar: money and items sold in the last interval-seconds (messages.yml mining.sell-summary).
      summary:
        enabled: true
        interval-seconds: 3
      # Price of one item. Mines can override prices in their own file.
      prices:
        STONE: 2
        COBBLESTONE: 1.5
        ANDESITE: 2.5
        DIORITE: 2.5
        GRANITE: 2.5
        DEEPSLATE: 3
        COAL_ORE: 8
        DEEPSLATE_COAL_ORE: 10
        COAL: 8
        IRON_ORE: 15
        DEEPSLATE_IRON_ORE: 18
        RAW_IRON: 15
        COPPER_ORE: 12
        RAW_COPPER: 12
        GOLD_ORE: 30
        DEEPSLATE_GOLD_ORE: 35
        RAW_GOLD: 30
        REDSTONE_ORE: 25
        LAPIS_ORE: 35
        DIAMOND_ORE: 80
        DEEPSLATE_DIAMOND_ORE: 95
        DIAMOND: 80
        EMERALD_ORE: 150
        EMERALD: 150
        NETHER_QUARTZ_ORE: 40
        QUARTZ_BLOCK: 120
        COAL_BLOCK: 72
        IRON_BLOCK: 135
        GOLD_BLOCK: 270
        REDSTONE_BLOCK: 225
        LAPIS_BLOCK: 315
        DIAMOND_BLOCK: 720
        EMERALD_BLOCK: 1350
        OBSIDIAN: 500
        AMETHYST_BLOCK: 900
        NETHERITE_BLOCK: 5000
        PRISMARINE: 400
        PURPUR_BLOCK: 600
        END_STONE: 300
        SEA_LANTERN: 1500

    # Turn a mined block into a different item (only when not autoselling).
    drops:
      COAL_ORE: COAL
      IRON_ORE: RAW_IRON
      GOLD_ORE: RAW_GOLD
      DIAMOND_ORE: DIAMOND
      EMERALD_ORE: EMERALD
      COPPER_ORE: RAW_COPPER

    autosell:
      # Every player has autosell (they can toggle it with /autosell). Set false to require
      # appleprison.autosell or the Autosell enchant.
      everyone: true
      permission: ""

    backpack:
      enabled: true
      capacity: "2500 + level * 2500"
      upgrade:
        currency: tokens
        cost: "25000 * pow(1.35, level)"
        max-level: 50

    # Currency given per counted block. Variables: blocks, prestige, rebirth, level (pickaxe)
    block-rewards:
      tokens: "0.5 + rebirth * 0.1"

    # Block milestones (total blocks mined by the player).
    milestones:
      # One-time 'at' milestones pay only one account per IP address (stops alts from claiming them again).
      ip-limit: false
      every:
        100000: ["tokens give {player} 10000", "[message]<prefix>Another <yellow>100,000</yellow> blocks mined!"]
      at:
        1000000: ["gems give {player} 1000", "[broadcast]<gold>{player} mined 1,000,000 blocks!"]

    nuke:
      max-blocks: 2000000

---

| [← Previous: mines.yml](File-mines-yml.md) | Page 96 of 120 · Default files | [Next: modifiers.yml →](File-modifiers-yml.md) |
|:---|:---:|---:|
