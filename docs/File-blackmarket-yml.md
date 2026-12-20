| [← Previous: blacklight.yml](File-blacklight-yml.md) | Page 77 of 120 · Default files | [Next: bombs.yml →](File-bombs-yml.md) |
|:---|:---:|---:|

# Rotating black market with limited stock.
    rotation-minutes: 120
    offers-per-rotation: 4
    # Optional opening hours (24h, in timezone), e.g. ["18-23", "0-2"]. Empty = always open.
    open-hours: []
    timezone: UTC
    menu:
      title: "<dark_gray>Black Market"
    pool:
      booster-tokens:
        weight: 10
        currency: gems
        price: 400
        stock: 20
        per-player: 2
        give-item: false
        commands: ["multiplier booster {player} tokens 3 15m"]
        item: {material: EXPERIENCE_BOTTLE, model: "appleprison:booster", custom-model-data: 9305, name: "<yellow>x3 Token Booster (15m)"}
      crystal:
        weight: 6
        currency: gems
        price: 1500
        stock: 5
        per-player: 1
        give-item: false
        commands: ["sockets give {player} amethyst"]
        item: {material: AMETHYST_SHARD, model: "appleprison:crystal_amethyst", custom-model-data: 9315, name: "<light_purple>Amethyst Crystal"}
      apple-bomb:
        weight: 8
        currency: tokens
        price: 500000
        stock: 15
        per-player: 3
        give-item: false
        commands: ["bomb give {player} apple 1"]
        item: {material: APPLE, model: "appleprison:apple_bomb", custom-model-data: 9101, name: "<red>Apple Bomb"}
      diamond-robot:
        weight: 2
        currency: gems
        price: 10000
        stock: 2
        per-player: 1
        give-item: false
        commands: ["robots give {player} diamond"]
        item: {material: DIAMOND_BLOCK, model: "appleprison:robot_diamond", custom-model-data: 9310, name: "<aqua>Diamond Robot"}
      autominer:
        weight: 8
        currency: tokens
        price: 300000
        stock: 25
        per-player: 2
        give-item: false
        commands: ["autominer give {player} 2h"]
        item: {material: CLOCK, model: "appleprison:autominer_voucher", custom-model-data: 9307, name: "<gold>2h Autominer"}

---

| [← Previous: blacklight.yml](File-blacklight-yml.md) | Page 77 of 120 · Default files | [Next: bombs.yml →](File-bombs-yml.md) |
|:---|:---:|---:|
