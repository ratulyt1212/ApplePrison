| [← Previous: icons.yml](File-icons-yml.md) | Page 70 of 120 · Default files | [Next: anticheat.yml →](File-anticheat-yml.md) |
|:---|:---:|---:|

# Custom items: tools, armor, keys and boxes. Give them with "[item] <id> [amount]" in any reward list
    # (battle pass, quests, jobs, crates, milestones...) or with /ap give <player> <id> [amount].
    # More files with an "items:" section can go in plugins/ApplePrison/items/.
    # Keys: material (or itemsadder:namespace:id, oraxen:id, nexo:id for custom item plugins), name, lore, glow, model, custom-model-data, equipment-model (worn armor look), color (leather),
    # enchants: {efficiency: 5}, unbreakable, skull, amount. {player} is the receiver's name.
    items:
      harvest-crown:
        material: GOLDEN_HELMET
        model: "appleprison:golden_helmet"
        custom-model-data: 9409
        equipment-model: "appleprison:golden"
        name: "<gold><bold>Harvest Crown"
        lore: ["<gray>Worn by the best miners of the month.", "", "<dark_gray>Earned by {player}"]
        enchants: {protection: 4, unbreaking: 3}
        unbreakable: true
        glow: true
      crimson-plate:
        material: LEATHER_CHESTPLATE
        color: "C81E28"
        model: "appleprison:crimson_chestplate"
        custom-model-data: 9406
        equipment-model: "appleprison:crimson"
        name: "<red><bold>Crimson Plate"
        lore: ["<gray>A battle pass exclusive."]
        enchants: {protection: 3, unbreaking: 3}
        unbreakable: true
      orchard-boots:
        material: LEATHER_BOOTS
        color: "3FA34D"
        model: "appleprison:orchard_boots"
        custom-model-data: 9404
        equipment-model: "appleprison:orchard"
        name: "<green><bold>Orchard Boots"
        lore: ["<gray>Light on your feet."]
        enchants: {feather_falling: 4, unbreaking: 3}
      lucky-ruby:
        material: RED_DYE
        model: "appleprison:crystal_ruby"
        custom-model-data: 9312
        name: "<red><bold>Lucky Ruby"
        lore: ["<gray>A rare gem from the black market.", "<gray>Trade it in /shop."]
        glow: true
      token-note:
        material: PAPER
        model: "appleprison:note_tokens"
        custom-model-data: 9303
        name: "<yellow><bold>Token Voucher"
        lore: ["<gray>Collectible from the monthly pass."]
      robot-box:
        material: CHEST
        model: "appleprison:robot_generator"
        custom-model-data: 9311
        name: "<gold><bold>Robot Box"
        lore: ["<gray>Bring it to an admin for a robot.", "<dark_gray>(Use /robots givegenerator for real generators)"]

---

| [← Previous: icons.yml](File-icons-yml.md) | Page 70 of 120 · Default files | [Next: anticheat.yml →](File-anticheat-yml.md) |
|:---|:---:|---:|
