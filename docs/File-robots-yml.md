| [← Previous: rebirths.yml](File-rebirths-yml.md) | Page 110 of 120 · Default files | [Next: scoreboard.yml →](File-scoreboard-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    #  ApplePrison  |  Packet-Based Minions / Robots that mine real blocks (100% Editable)
    # ==============================================================================

    slots:
      base: 3
      permissions:
        vip: {permission: appleprison.robots.vip, slots: 5}
        mvp: {permission: appleprison.robots.mvp, slots: 8}

    # Robots only work while their owner stands inside a mine or private mine they can use. Every swing each fed,
    # spawned robot breaks real blocks of that mine at or below the owner's feet. The blocks are sold / go to the
    # backpack like normal mining, and the tier bonus below is only earned on swings that broke something.
    mining:
      # Blocks around the owner a robot may pick from.
      radius: 6
      # Default seconds between swings and blocks per swing (tiers can override with swing-seconds / blocks).
      swing-seconds: 3
      blocks: "1 + floor(level / 5)"

    # Pay the stored tier bonus automatically every N minutes (0 = only with /robots collect).
    auto-collect-minutes: 5
    auto-collect-message: true

    # 100% Packet-Based Visual Minions (zero real entities, async tick, owner-only)
    visuals:
      enabled: true
      tick-interval: 4
      grow-animation: true
      break-cracks: true
      max-visible-per-player: 5
      follow-distance: 3.2

    # Minion Food / Fuel System (100% editable)
    food:
      enabled: true
      max-hours: 24
      starter-minutes: 60
      stop-when-empty: true
      items:
        bread:
          display: "<gold>Minion Bread"
          description: "Feeds a minion for 30m."
          material: BREAD
          minutes: 30
          currency: tokens
          cost: 15000
        golden-carrot:
          display: "<yellow>Minion Golden Carrot"
          description: "Feeds a minion for 2h."
          material: GOLDEN_CARROT
          minutes: 120
          currency: tokens
          cost: 50000
        enchanted-apple:
          display: "<light_purple>Minion Enchanted Apple"
          description: "Feeds a minion for 8h."
          material: ENCHANTED_GOLDEN_APPLE
          minutes: 480
          currency: gems
          cost: 250

    menu:
      title: "<dark_gray>Minions"

    item:
      material: IRON_BLOCK
      name: "{robot} <gray>Minion"
      lore:
        - "<gray>Right-click to add this minion"
        - "<gray>to your <white>/minions</white>."
      glow: true

    tiers:
      copper:
        display: "<#c87533>Copper"
        description: "Starter minion. Mines beside you and earns a money bonus."
        icon: COPPER_BLOCK
        pickaxe: STONE_PICKAXE
        model: "appleprison:robot_copper"
        custom-model-data: 9308
        currency: money
        amount: "25000 * level"
        interval-seconds: 60
        swing-seconds: 3
        blocks: "1 + floor(level / 5)"
        max-level: 25
        upgrade: {currency: tokens, cost: "5000 * pow(1.3, level)"}
        shop: {currency: tokens, cost: 50000}
      iron:
        display: "<white>Iron"
        description: "Mines beside you and earns a token bonus."
        icon: IRON_BLOCK
        pickaxe: IRON_PICKAXE
        model: "appleprison:robot_iron"
        custom-model-data: 9309
        currency: tokens
        amount: "150 * level"
        interval-seconds: 60
        swing-seconds: 2.5
        blocks: "1 + floor(level / 4)"
        max-level: 25
        upgrade: {currency: tokens, cost: "15000 * pow(1.3, level)"}
        shop: {currency: tokens, cost: 200000}
      emerald:
        display: "<#50c878>Emerald"
        description: "Fast miner with a big token bonus."
        icon: EMERALD_BLOCK
        pickaxe: DIAMOND_PICKAXE
        model: "appleprison:robot_iron"
        custom-model-data: 9309
        currency: tokens
        amount: "450 * level"
        interval-seconds: 60
        swing-seconds: 2
        blocks: "2 + floor(level / 4)"
        max-level: 30
        upgrade: {currency: tokens, cost: "45000 * pow(1.32, level)"}
        shop: {currency: tokens, cost: 750000}
      diamond:
        display: "<aqua>Diamond"
        description: "Elite miner that earns gems while it mines."
        icon: DIAMOND_BLOCK
        pickaxe: NETHERITE_PICKAXE
        model: "appleprison:robot_diamond"
        custom-model-data: 9310
        currency: gems
        amount: "2 * level"
        interval-seconds: 120
        swing-seconds: 1.5
        blocks: "3 + floor(level / 3)"
        max-level: 25
        upgrade: {currency: gems, cost: "500 * pow(1.35, level)"}
        shop: {currency: gems, cost: 2500}

    generators:
      basic:
        item:
          material: CHEST
          model: "appleprison:robot_generator"
          custom-model-data: 9311
          name: "<gold>Minion Generator"
          lore:
            - "<gray>Right-click for a random minion"
            - "<gray>Shift + right-click to open all"
          glow: true
        robots:
          copper: 60
          iron: 25
          emerald: 10
          diamond: 5

---

| [← Previous: rebirths.yml](File-rebirths-yml.md) | Page 110 of 120 · Default files | [Next: scoreboard.yml →](File-scoreboard-yml.md) |
|:---|:---:|---:|
