| [← Previous: skins.yml](File-skins-yml.md) | Page 115 of 120 · Default files | [Next: tournaments.yml →](File-tournaments-yml.md) |
|:---|:---:|---:|

# Crystals and attachments. Drop one onto your pickaxe in your inventory or use /sockets.
    # Bonus targets: any currency, blocks, xp, procs, passxp. Variables for slots: level (pickaxe level)
    crystal-slots: "min(5, 1 + floor(level / 50))"
    attachment-slots: "2"
    return-on-remove: true
    bonus-line: "<gray>{target}: <green>x{value}"
    crystal-hint: ["", "<dark_gray>Drop onto your pickaxe to socket it"]
    attachment-hint: ["", "<dark_gray>Drop onto your pickaxe to attach it"]
    menu:
      title: "<dark_gray>Crystals & attachments"
    crystals:
      ruby:
        display: "<red>Ruby Crystal"
        item: {material: RED_DYE, model: "appleprison:crystal_ruby", custom-model-data: 9312, name: "<red><bold>Ruby Crystal", glow: true}
        bonuses: {money: 1.05}
      topaz:
        display: "<yellow>Topaz Crystal"
        item: {material: YELLOW_DYE, model: "appleprison:crystal_topaz", custom-model-data: 9313, name: "<yellow><bold>Topaz Crystal", glow: true}
        bonuses: {tokens: 1.05}
      sapphire:
        display: "<aqua>Sapphire Crystal"
        item: {material: LIGHT_BLUE_DYE, model: "appleprison:crystal_sapphire", custom-model-data: 9314, name: "<aqua><bold>Sapphire Crystal", glow: true}
        bonuses: {gems: 1.05}
      amethyst:
        display: "<light_purple>Amethyst Crystal"
        item: {material: AMETHYST_SHARD, model: "appleprison:crystal_amethyst", custom-model-data: 9315, name: "<light_purple><bold>Amethyst Crystal", glow: true}
        bonuses: {procs: 1.03}
    attachments:
      grip:
        display: "<gray>Rubber Grip"
        item: {material: SLIME_BALL, model: "appleprison:attachment_grip", custom-model-data: 9316, name: "<gray><bold>Rubber Grip"}
        bonuses: {xp: 1.15}
      battery:
        display: "<green>Copper Battery"
        item: {material: COPPER_INGOT, model: "appleprison:attachment_battery", custom-model-data: 9317, name: "<green><bold>Copper Battery"}
        bonuses: {blocks: 1.1}
      lens:
        display: "<gold>Lucky Lens"
        item: {material: SPYGLASS, model: "appleprison:attachment_lens", custom-model-data: 9318, name: "<gold><bold>Lucky Lens"}
        bonuses: {passxp: 1.2}
    sounds:
      apply: BLOCK_AMETHYST_BLOCK_PLACE
      remove: BLOCK_AMETHYST_BLOCK_BREAK
      error: ENTITY_VILLAGER_NO

---

| [← Previous: skins.yml](File-skins-yml.md) | Page 115 of 120 · Default files | [Next: tournaments.yml →](File-tournaments-yml.md) |
|:---|:---:|---:|
