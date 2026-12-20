| [← Previous: vaults.yml](File-vaults-yml.md) | Page 119 of 120 · Default files | [Next: mines/example.yml →](File-mines-example-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison - Custom Vouchers
    # Commands:
    #   /voucher give <player|@online> <id> [amount]
    #   /voucher giveall <id> [amount]
    #   /voucher list
    #   /voucher reload
    # Each voucher has a unique UUID in the database so duplicated items cannot be redeemed.
    # ==============================================================================

    vouchers:
      tokens_small:
        display-name: "&#FFD000&lSmall Token Voucher &8(&f10,000&8)"
        material: PAPER
        glow: true
        custom-model-data: 0
        lore:
          - "&8┃ &7Reward: &#FFD00010,000 Tokens"
          - ""
          - "&#80FF00➟ Right-click to redeem"
          - "&8(Shift + Right-click to redeem all)"
        bulk: true
        permission: ""
        sound: "entity.player.levelup 0.8 1.4"
        particle: "FIREWORK"
        message: "<prefix>&#80FF00Redeemed &#FFD00010,000 Tokens &7voucher!"
        broadcast: ""
        actions:
          - "[console] tokens give {player} 10000"

      tokens_mega:
        display-name: "&#FF8A00&lMega Token Voucher &8(&f250,000&8)"
        material: PAPER
        glow: true
        custom-model-data: 0
        lore:
          - "&8┃ &7Reward: &#FFD000250,000 Tokens"
          - ""
          - "&#80FF00➟ Right-click to redeem"
          - "&8(Shift + Right-click to redeem all)"
        bulk: true
        permission: ""
        sound: "ui.toast.challenge_complete 0.8 1.2"
        particle: "END_ROD"
        message: "<prefix>&#80FF00Redeemed &#FFD000250,000 Tokens &7voucher!"
        broadcast: ""
        actions:
          - "[console] tokens give {player} 250000"

      gems_pouch:
        display-name: "&#5DDCFF&lGem Pouch Voucher &8(&f1,000 Gems&8)"
        material: AMETHYST_SHARD
        glow: true
        custom-model-data: 0
        lore:
          - "&8┃ &7Reward: &#5DDCFF1,000 Gems"
          - ""
          - "&#80FF00➟ Right-click to redeem"
          - "&8(Shift + Right-click to redeem all)"
        bulk: true
        permission: ""
        sound: "block.amethyst_cluster.break 0.9 1.3"
        particle: "ENCHANT"
        message: "<prefix>&#80FF00Redeemed &#5DDCFF1,000 Gems &7voucher!"
        broadcast: ""
        actions:
          - "[console] gems give {player} 1000"

      money_bundle:
        display-name: "&#80FF00&lMoney Bundle Voucher &8(&f$100,000&8)"
        material: EMERALD
        glow: true
        custom-model-data: 0
        lore:
          - "&8┃ &7Reward: &#80FF00$100,000 Money"
          - ""
          - "&#80FF00➟ Right-click to redeem"
          - "&8(Shift + Right-click to redeem all)"
        bulk: true
        permission: ""
        sound: "entity.experience_orb.pickup 0.9 1.2"
        particle: "HAPPY_VILLAGER"
        message: "<prefix>&#80FF00Redeemed &#80FF00$100,000 &7voucher!"
        broadcast: ""
        actions:
          - "[console] money give {player} 100000"

      booster_tokens:
        display-name: "&#C77DFF&l2x Token Booster &8(&f15m&8)"
        material: EXPERIENCE_BOTTLE
        glow: true
        custom-model-data: 0
        lore:
          - "&8┃ &7Reward: &#C77DFF2.0x Token Booster (15m)"
          - ""
          - "&#80FF00➟ Right-click to activate"
        bulk: false
        permission: ""
        sound: "block.beacon.activate 0.8 1.5"
        particle: "WITCH"
        message: "<prefix>&#80FF00Activated &#C77DFF2.0x Token Booster (15m)&#80FF00!"
        broadcast: ""
        actions:
          - "[console] multiplier booster {player} tokens 2 15m"

      example_rank:
        display-name: "&#FF4D6D&lExample Rank Voucher"
        material: NETHER_STAR
        glow: true
        custom-model-data: 0
        lore:
          - "&8┃ &7Example command & broadcast voucher"
          - "&8┃ &7Edit in &fvouchers.yml"
          - ""
          - "&#80FF00➟ Right-click to redeem"
        bulk: false
        permission: ""
        sound: "ui.toast.challenge_complete 0.9 1.1"
        particle: "TOTEM_OF_UNDYING"
        message: "<prefix>&#80FF00Redeemed &f{name}&#80FF00!"
        broadcast: "<prefix>&f{player} &#80FF00redeemed {name}&#80FF00!"
        actions:
          - "[console] tokens give {player} 50000"

---

| [← Previous: vaults.yml](File-vaults-yml.md) | Page 119 of 120 · Default files | [Next: mines/example.yml →](File-mines-example-yml.md) |
|:---|:---:|---:|
