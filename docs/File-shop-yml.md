| [← Previous: settings.yml](File-settings-yml.md) | Page 113 of 120 · Default files | [Next: skins.yml →](File-skins-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison - Shop Configuration (/shop)
    # Every category, item, price, currency, and permission is 100% configurable.
    # ==============================================================================
    title: "&#FF8A00ꜱʜᴏᴘ &8• &fCategories"
    rows: 3
    filler:
      material: BLACK_STAINED_GLASS_PANE
      name: " "

    categories:
      boosters:
        slot: 11
        title: "Boosters"
        rows: 4
        icon:
          material: EXPERIENCE_BOTTLE
          name: "&#FFD000Boosters"
          lore:
            - "&8┃ &7Temporary income multipliers"
            - ""
            - "&#80FF00➟ Click to browse"
        items:
          money-15m:
            currency: gems
            price: 200
            give-item: false
            commands: ["multiplier booster {player} money 2 15m"]
            item:
              material: EXPERIENCE_BOTTLE
              model: "appleprison:booster"
              custom-model-data: 9305
              name: "&#80FF002x Money Booster"
              lore:
                - "&8┃ &fDuration: &#5DDCFF15m"
                - "&8┃ &fMultiplier: &#80FF002.0x Money"
              glow: true
          tokens-15m:
            currency: gems
            price: 250
            give-item: false
            commands: ["multiplier booster {player} tokens 2 15m"]
            item:
              material: EXPERIENCE_BOTTLE
              model: "appleprison:booster"
              custom-model-data: 9305
              name: "&#FFD0002x Token Booster"
              lore:
                - "&8┃ &fDuration: &#5DDCFF15m"
                - "&8┃ &fMultiplier: &#FFD0002.0x Tokens"
              glow: true
          gems-15m:
            currency: gems
            price: 500
            give-item: false
            commands: ["multiplier booster {player} gems 2 15m"]
            item:
              material: DRAGON_BREATH
              model: "appleprison:factor_booster"
              custom-model-data: 9306
              name: "&#5DDCFF2x Gem Booster"
              lore:
                - "&8┃ &fDuration: &#5DDCFF15m"
                - "&8┃ &fMultiplier: &#5DDCFF2.0x Gems"
              glow: true

      bombs:
        slot: 12
        title: "Bombs"
        rows: 4
        icon:
          material: TNT
          name: "&#FF6B6BBombs"
          lore:
            - "&8┃ &7Explosive mine clearers"
            - ""
            - "&#80FF00➟ Click to browse"
        items:
          small:
            currency: tokens
            price: 15000
            bulk-amount: 16
            give-item: false
            commands: ["bomb give {player} small 1"]
            item:
              material: FIRE_CHARGE
              model: "appleprison:small_bomb"
              custom-model-data: 9102
              name: "&#FF8A00Small Bomb"
              lore:
                - "&8┃ &fBlast Radius: &#FFD0003 blocks"
              glow: true
          large:
            currency: tokens
            price: 60000
            bulk-amount: 16
            give-item: false
            commands: ["bomb give {player} large 1"]
            item:
              material: TNT
              model: "appleprison:large_bomb"
              custom-model-data: 9103
              name: "&#FF6B6BLarge Bomb"
              lore:
                - "&8┃ &fBlast Radius: &#FFD0006 blocks"
              glow: true
          apple:
            currency: gems
            price: 350
            bulk-amount: 8
            give-item: false
            commands: ["bomb give {player} apple 1"]
            item:
              material: APPLE
              model: "appleprison:apple_bomb"
              custom-model-data: 9101
              name: "&#FF6B6BApple Bomb"
              lore:
                - "&8┃ &fBlast Radius: &#FFD0009 blocks"
              glow: true

      blocks:
        slot: 13
        title: "Blocks"
        rows: 4
        icon:
          material: BRICKS
          name: "&#5DDCFFBlocks"
          lore:
            - "&8┃ &7For Private Mines & Plots"
            - ""
            - "&#80FF00➟ Click to browse"
        items:
          stone:
            currency: money
            price: 150
            bulk-amount: 64
            item:
              material: STONE
              name: "&fStone"
          cobblestone:
            currency: money
            price: 100
            bulk-amount: 64
            item:
              material: COBBLESTONE
              name: "&fCobblestone"
          oak-planks:
            currency: money
            price: 150
            bulk-amount: 64
            item:
              material: OAK_PLANKS
              name: "&fOak Planks"
          white-concrete:
            currency: money
            price: 300
            bulk-amount: 64
            item:
              material: WHITE_CONCRETE
              name: "&fWhite Concrete"
          smooth-quartz:
            currency: money
            price: 450
            bulk-amount: 64
            item:
              material: SMOOTH_QUARTZ
              name: "&fSmooth Quartz"
          obsidian:
            currency: money
            price: 2500
            bulk-amount: 64
            item:
              material: OBSIDIAN
              name: "&#5DDCFFObsidian"
          glass:
            currency: money
            price: 200
            bulk-amount: 64
            item:
              material: GLASS
              name: "&fGlass"
          torch:
            currency: money
            price: 500
            bulk-amount: 64
            item:
              material: TORCH
              name: "&#FFD000Torch"
          beacon:
            currency: tokens
            price: 50000
            bulk-amount: 4
            item:
              material: BEACON
              name: "&#5DDCFFBeacon"

      consumables:
        slot: 14
        title: "Consumables"
        rows: 4
        icon:
          material: GOLDEN_APPLE
          name: "&#80FF00Consumables"
          lore:
            - "&8┃ &7Food and mining potions"
            - ""
            - "&#80FF00➟ Click to browse"
        items:
          cooked-beef:
            currency: money
            price: 100
            bulk-amount: 32
            item:
              material: COOKED_BEEF
              name: "&fCooked Beef"
          golden-apple:
            currency: money
            price: 5000
            bulk-amount: 16
            item:
              material: GOLDEN_APPLE
              name: "&#FFD000Golden Apple"
          enchanted-golden-apple:
            currency: tokens
            price: 25000
            bulk-amount: 8
            item:
              material: ENCHANTED_GOLDEN_APPLE
              name: "&#FF8A00Enchanted Golden Apple"
              glow: true
          haste-potion:
            currency: tokens
            price: 10000
            bulk-amount: 8
            give-item: false
            commands: ["effect give {player} minecraft:haste 180 1"]
            item:
              material: POTION
              name: "&#FFD000Haste II Potion"
              lore:
                - "&8┃ &fEffect: &#5DDCFFHaste II (3m)"
              glow: true
          speed-potion:
            currency: tokens
            price: 8000
            bulk-amount: 8
            give-item: false
            commands: ["effect give {player} minecraft:speed 180 1"]
            item:
              material: POTION
              name: "&#5DDCFFSpeed II Potion"
              lore:
                - "&8┃ &fEffect: &#5DDCFFSpeed II (3m)"
              glow: true

      utility:
        slot: 15
        title: "Utility"
        rows: 4
        icon:
          material: ENDER_PEARL
          name: "&#FF8A00Utility"
          lore:
            - "&8┃ &7Essential prison tools & storage"
            - ""
            - "&#80FF00➟ Click to browse"
        items:
          ender-pearl:
            currency: money
            price: 1000
            bulk-amount: 16
            item:
              material: ENDER_PEARL
              name: "&#5DDCFFEnder Pearl"
          chest:
            currency: money
            price: 400
            bulk-amount: 16
            item:
              material: CHEST
              name: "&fChest"
          hopper:
            currency: money
            price: 2500
            bulk-amount: 16
            item:
              material: HOPPER
              name: "&fHopper"
          experience-bottle:
            currency: money
            price: 750
            bulk-amount: 32
            item:
              material: EXPERIENCE_BOTTLE
              name: "&#80FF00Experience Bottle"

      minions:
        slot: 16
        title: "Minions & Fuel"
        rows: 4
        icon:
          material: OBSERVER
          name: "&#4ECDC4Minions & Fuel"
          lore:
            - "&8┃ &7Buy Minion Generators & Minion Food"
            - ""
            - "&#80FF00➟ Click to browse"
        items:
          minion-generator:
            currency: tokens
            price: 125000
            bulk-amount: 4
            commands: ["robots givegenerator {player} basic {amount}"]
            item:
              material: CHEST
              name: "&#FFD000Minion Generator"
              lore:
                - "&7Right-click to roll a random Minion!"
          minion-bread:
            currency: tokens
            price: 15000
            bulk-amount: 8
            commands: ["robots givefood {player} bread {amount}"]
            item:
              material: BREAD
              name: "&#FFAA00Minion Bread"
              lore:
                - "&7Feeds a minion for &#FFD00030m&7."
          minion-golden-carrot:
            currency: tokens
            price: 50000
            bulk-amount: 8
            commands: ["robots givefood {player} golden-carrot {amount}"]
            item:
              material: GOLDEN_CARROT
              name: "&#FFD000Minion Golden Carrot"
              lore:
                - "&7Feeds a minion for &#FFD0002h&7."
          minion-enchanted-apple:
            currency: gems
            price: 250
            bulk-amount: 4
            commands: ["robots givefood {player} enchanted-apple {amount}"]
            item:
              material: ENCHANTED_GOLDEN_APPLE
              name: "&#D280FFMinion Enchanted Apple"
              lore:
                - "&7Feeds a minion for &#FFD0008h&7."

---

| [← Previous: settings.yml](File-settings-yml.md) | Page 113 of 120 · Default files | [Next: skins.yml →](File-skins-yml.md) |
|:---|:---:|---:|
