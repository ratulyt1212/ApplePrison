| [← Previous: casino.yml](File-casino-yml.md) | Page 81 of 120 · Default files | [Next: currencies.yml →](File-currencies-yml.md) |
|:---|:---:|---:|

# =====================================================================
    #  Block Collections (/collections)
    #  Every block a player mines is an album entry. Counts come from the same
    #  per-block counters /stats uses, so nothing is counted twice.
    #  "Drops" are collectibles other modules report (mine bosses, mutations...).
    # =====================================================================

    # true  = rewards are given the moment a tier / milestone is reached
    # false = players claim them in /collections (click an entry or "Claim All")
    auto-claim: false

    # Toast shown when a player discovers an entry, reaches a tier or a milestone.
    # Texts live in messages.yml under collections.toast-*  ("title|subtitle").
    notify:
      style: title            # title, actionbar, chat or none
      discover-sound: "block.amethyst_block.chime 1 1.4"
      tier-sound: "entity.player.levelup 0.7 1.3"
      milestone-sound: "ui.toast.challenge_complete 0.6 1.1"
      particle: HAPPY_VILLAGER  # NONE to disable (particles that need extra data are not supported)
      particle-count: 20

    # Tiers every entry uses unless its category or an override says otherwise.
    # amount  = blocks needed (plain number), display = how the tier is shown,
    # rewards = action lines (see Actions: [give], [item], [console], [message]...).
    # Placeholders in rewards: {player} {entry} {tier} {tier_name} {amount}
    default-tiers:
      - amount: 100
        display: "&#B0B0B0Tier I"
        rewards: ["[give] tokens 100"]
      - amount: 1000
        display: "&#80FF00Tier II"
        rewards: ["[give] tokens 1000"]
      - amount: 10000
        display: "&#5DDCFFTier III"
        rewards: ["[give] tokens 10000", "[give] gems 5"]
      - amount: 100000
        display: "&#C77DFFTier IV"
        rewards: ["[give] tokens 100000", "[give] gems 25"]
      - amount: 1000000
        display: "&#FFD000Tier V"
        rewards: ["[give] tokens 1000000", "[give] gems 100"]

    # Album categories, shown in this order. A block can only be in one category
    # (first one wins). "tiers:" here replaces default-tiers for the whole category.
    categories:
      stone:
        name: "&#B0B0B0ꜱᴛᴏɴᴇ"
        icon: STONE
        materials: [STONE, COBBLESTONE, GRANITE, DIORITE, ANDESITE, DEEPSLATE, COBBLED_DEEPSLATE, TUFF, CALCITE,
                    SMOOTH_STONE, STONE_BRICKS, SANDSTONE, RED_SANDSTONE]
      ores:
        name: "&#FFD000ᴏʀᴇꜱ"
        icon: DIAMOND_ORE
        materials: [COAL_ORE, IRON_ORE, COPPER_ORE, GOLD_ORE, REDSTONE_ORE, LAPIS_ORE, DIAMOND_ORE, EMERALD_ORE,
                    DEEPSLATE_COAL_ORE, DEEPSLATE_IRON_ORE, DEEPSLATE_COPPER_ORE, DEEPSLATE_GOLD_ORE,
                    DEEPSLATE_REDSTONE_ORE, DEEPSLATE_LAPIS_ORE, DEEPSLATE_DIAMOND_ORE, DEEPSLATE_EMERALD_ORE]
      minerals:
        name: "&#5DDCFFᴍɪɴᴇʀᴀʟ ʙʟᴏᴄᴋꜱ"
        icon: DIAMOND_BLOCK
        materials: [COAL_BLOCK, IRON_BLOCK, COPPER_BLOCK, GOLD_BLOCK, REDSTONE_BLOCK, LAPIS_BLOCK, DIAMOND_BLOCK,
                    EMERALD_BLOCK, QUARTZ_BLOCK, AMETHYST_BLOCK, RAW_IRON_BLOCK, RAW_GOLD_BLOCK, RAW_COPPER_BLOCK]
      nether:
        name: "&#FF6B6Bɴᴇᴛʜᴇʀ"
        icon: NETHERRACK
        materials: [NETHERRACK, NETHER_QUARTZ_ORE, NETHER_GOLD_ORE, BASALT, SMOOTH_BASALT, BLACKSTONE,
                    GILDED_BLACKSTONE, SOUL_SAND, SOUL_SOIL, MAGMA_BLOCK, GLOWSTONE, NETHER_BRICKS,
                    CRIMSON_NYLIUM, WARPED_NYLIUM]
      end:
        name: "&#E3D7A3ᴛʜᴇ ᴇɴᴅ"
        icon: END_STONE
        materials: [END_STONE, END_STONE_BRICKS, PURPUR_BLOCK, OBSIDIAN, CRYING_OBSIDIAN]
      rare:
        name: "&#C77DFFʀᴀʀᴇ"
        icon: ANCIENT_DEBRIS
        materials: [ANCIENT_DEBRIS, NETHERITE_BLOCK, SPONGE, PRISMARINE, SEA_LANTERN, BEACON]
        tiers:
          - amount: 10
            display: "&#B0B0B0Tier I"
            rewards: ["[give] gems 10"]
          - amount: 100
            display: "&#80FF00Tier II"
            rewards: ["[give] gems 50"]
          - amount: 1000
            display: "&#5DDCFFTier III"
            rewards: ["[give] gems 250"]
          - amount: 10000
            display: "&#C77DFFTier IV"
            rewards: ["[give] gems 1000"]
          - amount: 100000
            display: "&#FFD000Tier V"
            rewards: ["[give] gems 5000"]

    # Every mined block no category lists ends up here.
    other:
      name: "&fᴏᴛʜᴇʀ"
      icon: CHEST
      # tiers: [...]  (optional, defaults to default-tiers)

    # Collectible drops reported by other modules (CollectionModule#recordDrop).
    # Drops not listed here still show up once a player gets them (PAPER icon).
    drops:
      name: "&#FF8A00ᴅʀᴏᴘꜱ"
      icon: NETHER_STAR
      tiers:
        - amount: 1
          display: "&#B0B0B0Found"
          rewards: []
        - amount: 10
          display: "&#80FF00Tier I"
          rewards: ["[give] gems 25"]
        - amount: 100
          display: "&#5DDCFFTier II"
          rewards: ["[give] gems 250"]
        - amount: 1000
          display: "&#FFD000Tier III"
          rewards: ["[give] gems 2500"]
      entries:
        boss_core:
          name: "&#FF6B6BBoss Core"
          icon: HEART_OF_THE_SEA
        mutated_shard:
          name: "&#C77DFFMutated Shard"
          icon: AMETHYST_SHARD

    # Per-entry tier overrides (material name, or drop:<id>). Beats category tiers.
    overrides:
      BEACON:
        - amount: 1
          display: "&#5DDCFFFound"
          rewards: ["[give] gems 100"]
        - amount: 50
          display: "&#FFD000Master"
          rewards: ["[give] gems 2500"]

    # Album-wide milestones.
    #   type: discover -> discover <amount> entries
    #   type: tier     -> reach tier <tier> on <amount> entries
    milestones:
      discover-10:
        name: "&#80FF00Collector"
        icon: BOOK
        type: discover
        amount: 10
        rewards: ["[give] tokens 25000"]
      discover-25:
        name: "&#5DDCFFArchivist"
        icon: WRITABLE_BOOK
        type: discover
        amount: 25
        rewards: ["[give] tokens 100000", "[give] gems 50"]
      discover-50:
        name: "&#FFD000Curator"
        icon: ENCHANTED_BOOK
        type: discover
        amount: 50
        rewards: ["[give] tokens 500000", "[give] gems 250"]
      tier3-20:
        name: "&#C77DFFDeep Digger"
        icon: DIAMOND_PICKAXE
        type: tier
        tier: 3
        amount: 20
        rewards: ["[give] gems 1000"]

---

| [← Previous: casino.yml](File-casino-yml.md) | Page 81 of 120 · Default files | [Next: currencies.yml →](File-currencies-yml.md) |
|:---|:---:|---:|
