| [← Previous: ascension.yml](File-ascension-yml.md) | Page 74 of 120 · Default files | [Next: battlepass.yml →](File-battlepass-yml.md) |
|:---|:---:|---:|

# AFK autominer. Players with autominer time mine virtually every interval.
    # Create a region: /mine wand, select the area, /autominer setregion <name>. Set a warp: /autominer setteleport
    interval-seconds: 10
    permission: ""
    max-time-seconds: 604800

    # Region rules:
    #   require-region: true  -> must stand in a configured autominer region (or a mine if allow-in-mines is true)
    #   require-region: false -> autominer works anywhere
    require-region: true
    allow-in-mines: false

    # Blocks "mined" per interval. Variables: efficiency, fortune (enchant levels), level (pickaxe), prestige, rebirth
    blocks-per-interval: "20 + efficiency * 0.15"
    # Money uses the average sell price of this mine's blocks. Leave empty to use reward-block's price.
    reward-mine: ""
    reward-block: STONE
    # Extra currency per interval. Variable: blocks
    extra-rewards:
      tokens: "blocks * 0.3"
    count-blocks: true
    pickaxe-progress: true

    # 100% packet-based visuals & sounds on each autominer cycle (respects /settings toggles)
    effects:
      enabled: true
      particle: HAPPY_VILLAGER
      particle-count: 14
      particle-radius: 1.15
      accent-particle: ENCHANT
      accent-count: 12
      block-crack-packet: true
      cycle-sound: ENTITY_EXPERIENCE_ORB_PICKUP
      cycle-sound-volume: 0.35
      cycle-sound-pitch: 1.4
      toggle-on-sound: BLOCK_NOTE_BLOCK_PLING
      toggle-off-sound: BLOCK_NOTE_BLOCK_BASS
      buy-sound: ENTITY_PLAYER_LEVELUP
      teleport-sound: ENTITY_ENDERMAN_TELEPORT

    buy:
      currency: tokens
      packages:
        - {time: 10m, cost: 25000}
        - {time: 1h, cost: 125000}
        - {time: 6h, cost: 600000}
        - {time: 1d, cost: 2000000}
    menu:
      title: "<dark_gray>Autominer"
    voucher-item:
      material: CLOCK
      model: "appleprison:autominer_voucher"
      custom-model-data: 9307
      name: "<gold><bold>Autominer Time"
      lore: ["<gray>Adds <white>{time}</white> of autominer time", "", "<yellow>Right-click to redeem"]
      glow: true
    regions: {}

---

| [← Previous: ascension.yml](File-ascension-yml.md) | Page 74 of 120 · Default files | [Next: battlepass.yml →](File-battlepass-yml.md) |
|:---|:---:|---:|
