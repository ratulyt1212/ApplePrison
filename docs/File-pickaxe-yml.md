| [← Previous: pets.yml](File-pets-yml.md) | Page 103 of 120 · Default files | [Next: prestiges.yml →](File-prestiges-yml.md) |
|:---|:---:|---:|

# The prison pickaxe.
    item:
      material: DIAMOND_PICKAXE
      # Materials a skin may switch the pickaxe to.
      allowed-materials: [WOODEN_PICKAXE, STONE_PICKAXE, IRON_PICKAXE, GOLDEN_PICKAXE, DIAMOND_PICKAXE, NETHERITE_PICKAXE]
      unbreakable: true
      # {owner} {level} {max-level} {blocks} {xp} {xp-needed} {progress} {percent} {skin}
      name: "<brand><bold>{owner}'s Pickaxe</bold></brand> <dark_gray>[<highlight>{level}<dark_gray>]"
      lore:
        - "<muted>Blocks mined: <white>{blocks}"
        - "<muted>Level <highlight>{level}</highlight><muted>: {progress} <white>{percent}"
        - ""
        - "{enchants}"
        - ""
        - "<dark_gray>Right-click air or /enchant to upgrade"
      enchant-line: "<dark_gray>▪ {color}{name} <white>{level}"
      ascension-suffix: " <light_purple>{stars}"
      no-enchants: "<dark_gray>No enchants yet"
      roman-numerals: false
      # Lore with the live block counter refreshes at most this often (milliseconds).
      lore-refresh-ms: 1000

    # Enchant levels a new pickaxe starts with.
    starting-enchants:
      efficiency: 5
      fortune: 1

    first-join:
      give-pickaxe: true
      slot: 0

    levels:
      max: 500
      # XP needed to go from {level} to the next level.
      xp-required: "250 * pow(level, 1.45)"
      xp-per-block: 1
      # Multipliers for each XP source (set to 0 to disable XP from that source).
      exp-sources:
        manual: 1.0
        area-enchants: 1.0
        autominer: 1.0
        api: 1.0
      # Shows pickaxe level/progress on the vanilla XP bar while held (client-side only, real XP is untouched).
      show-on-exp-bar: true
      level-up-sound: "entity.player.levelup 1 1.6"
      rewards:
        every:
          10: ["tokens give {player} 5000"]
          50: ["gems give {player} 250"]
        at:
          100: ["[broadcast]<gold>{player}'s pickaxe reached level 100!"]

    protection:
      # Soulbound: the pickaxe can't be dropped or put in chests and is kept on death.
      prevent-drop: true
      prevent-storing: true
      keep-on-death: true
      prevent-despawn: true
      prevent-other-pickup: true
      # Removes copies of the same pickaxe (same unique id) from an inventory and alerts staff.
      dupe-detection: true

    sounds:
      skin-equip: ITEM_ARMOR_EQUIP_DIAMOND
      skin-unlock: ENTITY_PLAYER_LEVELUP
      error: ENTITY_VILLAGER_NO

---

| [← Previous: pets.yml](File-pets-yml.md) | Page 103 of 120 · Default files | [Next: prestiges.yml →](File-prestiges-yml.md) |
|:---|:---:|---:|
