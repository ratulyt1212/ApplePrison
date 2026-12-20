| [← Previous: shop.yml](File-shop-yml.md) | Page 114 of 120 · Default files | [Next: sockets.yml →](File-sockets-yml.md) |
|:---|:---:|---:|

# Pickaxe skins. Each one uses the ApplePrison resource pack (resourcepack/ in the download):
    #   model: item model id (1.21.4+ clients)   custom-model-data: fallback for older clients and Geyser mappings
    # Unlock with a permission or buy them with a currency. Skins with no permission and cost 0 are free.
    default-skin: ""
    skins:
      seedling:
        display: "<green>Seedling"
        material: DIAMOND_PICKAXE
        model: "appleprison:seedling_pickaxe"
        custom-model-data: 9001
        cost: {currency: gems, amount: 0}
        required-level: 1
        description: ["<gray>A sprouting twig with a leaf on top."]
        bedrock-icon: "textures/appleprison/seedling_pickaxe"
      orchard:
        display: "<dark_green>Orchard"
        material: DIAMOND_PICKAXE
        model: "appleprison:orchard_pickaxe"
        custom-model-data: 9002
        cost: {currency: gems, amount: 500}
        required-level: 10
        description: ["<gray>Carved from an old apple tree."]
        bedrock-icon: "textures/appleprison/orchard_pickaxe"
      crimson:
        display: "<red>Crimson Apple"
        material: DIAMOND_PICKAXE
        model: "appleprison:crimson_pickaxe"
        custom-model-data: 9003
        cost: {currency: gems, amount: 2500}
        required-level: 25
        description: ["<gray>Polished like a ripe red apple."]
        bedrock-icon: "textures/appleprison/crimson_pickaxe"
      golden:
        display: "<gold>Golden Apple"
        material: DIAMOND_PICKAXE
        model: "appleprison:golden_pickaxe"
        custom-model-data: 9004
        cost: {currency: gems, amount: 10000}
        required-level: 50
        description: ["<gray>Gleams with enchanted gold."]
        bedrock-icon: "textures/appleprison/golden_pickaxe"
      cider:
        display: "<#d99a2b>Cider"
        material: DIAMOND_PICKAXE
        model: "appleprison:cider_pickaxe"
        custom-model-data: 9005
        cost: {currency: gems, amount: 25000}
        required-level: 75
        description: ["<gray>Amber glass with a copper band."]
        bedrock-icon: "textures/appleprison/cider_pickaxe"
      frost:
        display: "<aqua>Frostbite"
        material: DIAMOND_PICKAXE
        model: "appleprison:frost_pickaxe"
        custom-model-data: 9006
        cost: {currency: gems, amount: 50000}
        required-level: 120
        description: ["<gray>Ice that never melts."]
        bedrock-icon: "textures/appleprison/frost_pickaxe"
      ember:
        display: "<#ff6a00>Ember"
        material: NETHERITE_PICKAXE
        model: "appleprison:ember_pickaxe"
        custom-model-data: 9007
        cost: {currency: gems, amount: 100000}
        required-level: 200
        description: ["<gray>Still glowing from the forge."]
        bedrock-icon: "textures/appleprison/ember_pickaxe"
        multipliers: { money: 1.05, tokens: 1.05 }
      void:
        display: "<dark_purple>Void Core"
        material: NETHERITE_PICKAXE
        model: "appleprison:void_pickaxe"
        custom-model-data: 9008
        permission: appleprison.skin.void
        cost: {currency: gems, amount: 0}
        required-level: 300
        description: ["<gray>A sliver of the end itself.", "<light_purple>Store exclusive"]
        bedrock-icon: "textures/appleprison/void_pickaxe"
        multipliers: { money: 1.15, tokens: 1.15, xp: 1.10 }
      aurora:
        display: "<gradient:#4fd1c5:#b48cff>Aurora"
        material: NETHERITE_PICKAXE
        model: "appleprison:aurora_pickaxe"
        custom-model-data: 9009
        cost: {currency: gems, amount: 250000}
        required-level: 250
        description: ["<gray>Northern lights that never sit still.", "<light_purple>Animated"]
        bedrock-icon: "textures/appleprison/aurora_pickaxe"
        multipliers: { money: 1.08, tokens: 1.08, xp: 1.05 }
      celestial:
        display: "<#8fa8ff>Celestial"
        material: NETHERITE_PICKAXE
        model: "appleprison:celestial_pickaxe"
        custom-model-data: 9010
        cost: {currency: gems, amount: 400000}
        required-level: 350
        description: ["<gray>Stars twinkle across the blade.", "<light_purple>Animated"]
        bedrock-icon: "textures/appleprison/celestial_pickaxe"
        multipliers: { money: 1.12, tokens: 1.12, xp: 1.10 }
      molten:
        display: "<#ff9a1f>Molten Core"
        material: NETHERITE_PICKAXE
        model: "appleprison:molten_pickaxe"
        custom-model-data: 9011
        cost: {currency: gems, amount: 600000}
        required-level: 400
        description: ["<gray>Lava still flows through its veins.", "<light_purple>Animated"]
        bedrock-icon: "textures/appleprison/molten_pickaxe"
        multipliers: { money: 1.15, tokens: 1.15, xp: 1.15 }
      crystal:
        display: "<#b48cff>Crystal"
        material: DIAMOND_PICKAXE
        model: "appleprison:crystal_pickaxe"
        custom-model-data: 9012
        cost: {currency: gems, amount: 150000}
        required-level: 150
        description: ["<gray>Cut from a single amethyst.", "<light_purple>Animated"]
        bedrock-icon: "textures/appleprison/crystal_pickaxe"
        multipliers: { money: 1.04, tokens: 1.04 }
    menu:
      title: "<dark_gray>Pickaxe skins"
      filler: {material: BLACK_STAINED_GLASS_PANE, name: " "}
      icons:
        equipped: {name: "{skin} <green>(equipped)", lore: ["", "<green>Equipped - click to remove"]}
        owned: {name: "{skin}", lore: ["", "<yellow>Click to equip"]}
        locked: {name: "{skin} <red>(locked)", lore: ["", "<gray>Cost: {cost}", "<gray>Needs pickaxe level {level}", "<yellow>Click to buy"]}

---

| [← Previous: shop.yml](File-shop-yml.md) | Page 114 of 120 · Default files | [Next: sockets.yml →](File-sockets-yml.md) |
|:---|:---:|---:|
