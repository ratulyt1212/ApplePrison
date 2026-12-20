| [← Previous: prestiges.yml](File-prestiges-yml.md) | Page 105 of 120 · Default files | [Next: quests.yml →](File-quests-yml.md) |
|:---|:---:|---:|

# Private mines are generated in their own void world. No schematics needed.
    #
    # Map maker: build any map, select it with /pm admin wand, save it with /pm admin create <name>, then set the
    # mine start, max expansion and spawns with /pm admin edit <name>. Maps live in pmine-templates/.
    # New mines use default-template (empty = the classic generated box). Players switch with /pm map.
    default-template: jungle
    # Only mine blocks can be broken on a plot; nothing can be placed. Admins in creative can still build.
    protect-plots: true
    # Players who fall off a plot are teleported back to its spawn instead of dying in the void.
    void-teleport: true
    # Players who die on a plot (boss, mobs, anything) respawn at that plot's spawn instead of the main spawn.
    respawn-in-mine: true
    templates:
      # writes the built-in Jungle Ruins map on first start
      generate-default-map: true
      # chunks pasted per tick when a map is built (higher = faster, more lag)
      paste-chunks-per-tick: 6
      change-cooldown-seconds: 300
    # Folia cannot create worlds while running: point this at a world that is loaded at start-up
    # (an empty one can use the generator "ApplePrison").
    world: appleprison_pmines
    grid-spacing: 256
    y-level: 100
    depth: 30
    display-name: "<gold>{owner}'s Mine"
    wall-material: BEDROCK
    border-material: SMOOTH_QUARTZ
    platform-material: POLISHED_ANDESITE
    fly: true
    packet-mode: false
    packet-border: true

    # Optional Private Mine themes (/pm theme <id>). If schematic is set and WorldEdit is installed, it pastes plugins/ApplePrison/schematics/<file>.
    themes:
      default:
        display: "Default"
        wall-material: BEDROCK
        border-material: SMOOTH_QUARTZ
        platform-material: POLISHED_ANDESITE
        pillar-material: QUARTZ_PILLAR
        trim-material: SEA_LANTERN
        pillar-height: 0
        schematic: ""
      void:
        display: "Void Obsidian"
        wall-material: OBSIDIAN
        border-material: CRYING_OBSIDIAN
        platform-material: DEEPSLATE_TILES
        pillar-material: OBSIDIAN
        trim-material: AMETHYST_BLOCK
        pillar-height: 4
        schematic: ""
      cyber:
        display: "Cyber Prism"
        wall-material: BLACK_CONCRETE
        border-material: CYAN_CONCRETE
        platform-material: GRAY_CONCRETE
        pillar-material: PRISMARINE_BRICKS
        trim-material: SEA_LANTERN
        pillar-height: 4
        schematic: ""
      nether:
        display: "Infernal Nether"
        wall-material: BLACKSTONE
        border-material: NETHER_BRICKS
        platform-material: POLISHED_BLACKSTONE_BRICKS
        pillar-material: GILDED_BLACKSTONE
        trim-material: SHROOMLIGHT
        pillar-height: 4
        schematic: ""
    # Who may create a mine with /pm create ("" = everyone). Admin "free" creation skips it.
    create-permission: ""
    # Longest name and MOTD owners can set.
    name-max-length: 32
    motd-max-length: 64
    # Most players on one mine's whitelist / ban list (0 = no limit).
    max-whitelist: 0
    max-banned: 0
    # Where kicked or locked-out visitors go: spawn (first world), world (their current world's spawn) or "world,x,y,z,yaw,pitch".
    kick-location: spawn
    # Currency visitors pay the entry fee in ("" = upgrade-currency). If it is the tax currency the fee is added to
    # unclaimed tax, otherwise it is paid to the owner straight away.
    entry-fee-currency: ""
    # Currency tax is collected and paid in ("" = the sell currency from mining.yml).
    tax-currency: ""
    # Per-player border around the plot (packet-border must be on).
    border:
      padding: 16
      damage-amount: 0.0
      damage-buffer: 5.0
      warning-distance: 0
    # Console commands ({player}, {size}, {tier}, {level}). Prefix lines like other actions: "[console] give {player} diamond 1".
    commands:
      on-create: []
      on-upgrade-size: []
      on-upgrade-tier: []
    instant-tax-payout: false
    open-by-default: false
    default-tax: 5
    max-tax: 30
    default-entry-fee: 0
    max-entry-fee: 500000
    block-change-cooldown-seconds: 60
    create-cost: {currency: money, amount: 0}
    upgrade-currency: tokens
    reset:
      interval: 300
      percent: 70
      min-percent: 20
      max-percent: 95
      cooldown-seconds: 10
    selectable-blocks:
      - STONE
      - COBBLESTONE
      - COAL_BLOCK
      - IRON_BLOCK
      - GOLD_BLOCK
      - REDSTONE_BLOCK
      - LAPIS_BLOCK
      - DIAMOND_BLOCK
      - EMERALD_BLOCK
      - NETHERITE_BLOCK
    # Mine width per size level (odd numbers look best). The first entry is the starting size.
    # Each entry may also set currency (default upgrade-currency), permission (needed to buy it) and commands (run on buy):
    #   - {size: 101, cost: 500, currency: gems, permission: "appleprison.pmine.size.vip", commands: ["[message] <gold>Huge!"]}
    size-upgrades:
      - {size: 15, cost: 0}
      - {size: 21, cost: 250000}
      - {size: 31, cost: 1000000}
      - {size: 45, cost: 5000000}
      - {size: 61, cost: 25000000}
      - {size: 81, cost: 100000000}
    # Block palettes per tier. The first entry is the starting tier. Entries take currency, permission and commands too.
    block-tiers:
      - {name: "Stone", cost: 0, palette: {STONE: 80, COAL_ORE: 20}}
      - {name: "Iron", cost: 500000, palette: {STONE: 50, IRON_ORE: 35, COAL_ORE: 15}}
      - {name: "Gold", cost: 2500000, palette: {STONE: 40, GOLD_ORE: 40, IRON_ORE: 20}}
      - {name: "Diamond", cost: 15000000, palette: {DEEPSLATE: 40, DIAMOND_ORE: 40, GOLD_ORE: 20}}
      - {name: "Emerald", cost: 75000000, palette: {DEEPSLATE: 30, EMERALD_ORE: 50, DIAMOND_ORE: 20}}
      - {name: "Treasure", cost: 300000000, palette: {EMERALD_BLOCK: 30, DIAMOND_BLOCK: 40, GOLD_BLOCK: 30}}

---

| [← Previous: prestiges.yml](File-prestiges-yml.md) | Page 105 of 120 · Default files | [Next: quests.yml →](File-quests-yml.md) |
|:---|:---:|---:|
