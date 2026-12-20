| [← Previous: orbs.yml](File-orbs-yml.md) | Page 102 of 120 · Default files | [Next: pickaxe.yml →](File-pickaxe-yml.md) |
|:---|:---:|---:|

# Pets give multipliers while equipped (one at a time) and follow you as floating companions.
    # Unlock with a permission, a pet item (/pets give), or by hatching a Pet Mystery Egg (/pets egg).
    menu:
      title: "<dark_gray>Pets"
      bonus-line: "<gray>{target}: <green>x{value}"

    companion:
      enabled: true
      height-offset: 1.45
      side-offset: 0.9
      back-offset: 0.9
      bob-amplitude: 0.14
      scale: 0.65
      particles: true
      name-format: "{rarity_color}{pet} &8• &#5DDCFFLv.{level}{prestige_tag}"

    # Equipped pets mine blocks next to you, but only while you stand inside a mine or private mine you can use.
    # They never break anything outside a mine. Pet-mined blocks are sold/added to your backpack like normal blocks,
    # give pet XP, but no pickaxe XP and no enchant procs.
    mining:
      enabled: true
      interval-ticks: 40          # how often pets swing (20 = 1 second)
      radius: 4                   # blocks around you a pet may pick from
      blocks: 1                   # blocks per swing (a pet's own mining-blocks overrides this)
      extra-block-every-levels: 10
      prestige-extra-blocks: 1    # extra blocks per pet prestige
      max-blocks: 10
      effects: true               # particle trail + break sound

    rarities:
      common:
        display: "Common"
        color: "&7"
        weight: 50
        multiplier: 1.0
      rare:
        display: "Rare"
        color: "&#5DDCFF"
        weight: 30
        multiplier: 1.25
      legendary:
        display: "Legendary"
        color: "&#FFD000"
        weight: 12
        multiplier: 1.6
      mythical:
        display: "Mythical"
        color: "&#C855FF"
        weight: 6
        multiplier: 2.1
      pristine:
        display: "Pristine"
        color: "&#FF55AA"
        weight: 2
        multiplier: 2.8

    leveling:
      max-level: 50
      max-prestige: 10
      xp-per-block: 2.0
      xp-base: 100.0
      xp-multiplier: 1.15
      currency: tokens
      cost-base: 5000
      cost-multiplier: 1.18
      bonus-per-level: 0.02
      bonus-per-prestige: 0.25

    egg:
      material: GHAST_SPAWN_EGG
      name: "&#FFD000Pet Mystery Egg"
      glow: true
      hatching-ticks: 40
      lore:
        - "&7Right-click to hatch a random pet!"
        - "&8┃ &fRarity: {rarity}"

    # With the ApplePrison resource pack, pets are animated sprites and each skin has its own animated version
    # (item model appleprison:pet_<pet><model-suffix>, e.g. pet_owl_frost). head-texture is only used without the pack.
    skins:
      default:
        display: "&7Default"
        head-texture: ""
      golden:
        display: "&#FFD000Golden"
        head-texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZTkyZWFhY2QyOTBlYWQzN2ViMWEyMDJhYzczNjdmMzJiZTc0Y2Y0YWM3NzIzZTA2N2M0NjU4YmY2MmMzZGJkNiJ9fX0="
      frost:
        display: "&#5DDCFFFrost"
        head-texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMjRkNDU2NGMyYjFhMTAyOTliNjcyNjhjY2EzYTc2MTY0MGVkZTdmOTcyODU1OTJjOTJhNTBmMzFlY2M1YTE1In19fQ=="
      crimson:
        display: "&#FF4444Crimson"
        head-texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNWMxZjY2MzgwMTc5NjAwOThlNDg5OGE0Y2ZkNTlkMTMyMDdjNjcyMmJkZTAxMDcwZTc0MWU5ZTIwNmU1NWI5OSJ9fX0="
      void:
        display: "&#9B59B6Void"
        head-texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzY4MjYxNDhiMmNmYTFmNDJhNTg1Yzk4M2JhM2E2MjEwNmY3NGM0MzhjMTBhMzIzNzgxZDdjNGRlOWM4ZWFlYSJ9fX0="

    pets:
      worm:
        display: "<light_purple>Apple Worm"
        icon: {material: PINK_DYE, model: "appleprison:pet_worm", custom-model-data: 9201, name: "<light_purple>Apple Worm"}
        head-texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYmMxNDg1NGU2NGFiMmYyMDVlM2MwYWE5ZjcwOTYxZjc0ZjNiMTIzNmMzZjQxOGFkODQwNzM2ODI1NmU3YmVjOCJ9fX0="
        bonuses: {money: 1.1}
        mining-blocks: 1
      hedgehog:
        display: "<gold>Orchard Hedgehog"
        icon: {material: BROWN_DYE, model: "appleprison:pet_hedgehog", custom-model-data: 9202, name: "<gold>Orchard Hedgehog"}
        head-texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjhlY2QwZWIxZjY5ZWVlYjNiNWM3Y2FhNGVlMTg4NzE2OGUzMmNiZjViNzY1YTYzNTEwMmUxNzljNTEzMzQxIn19fQ=="
        bonuses: {tokens: 1.15, xp: 1.1}
        mining-blocks: 1
      owl:
        display: "<white>Night Owl"
        icon: {material: FEATHER, model: "appleprison:pet_owl", custom-model-data: 9203, name: "<white>Night Owl"}
        head-texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjIwMjZkYTIxNGIwYTU0NGYyMDMzNGVlMGMxZDc1ODczMGM2MzVhNWEzYmJiY2VkOWVlY2FkNTgyMDBkYWY5YyJ9fX0="
        bonuses: {gems: 1.15, procs: 1.05}
        mining-blocks: 2
      phoenix:
        display: "<#ff6a00>Phoenix"
        icon: {material: BLAZE_POWDER, model: "appleprison:pet_phoenix", custom-model-data: 9204, name: "<#ff6a00>Phoenix"}
        head-texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvM2Q4NjA3MjFkMzZiYjliNzllZWY3ZTM5MGQzYzQ4MTRhZTU1MDhhODkyOTE5ODI1OWJkMTgyYmY3NjE4MGI1In19fQ=="
        permission: appleprison.pet.phoenix
        bonuses: {money: 1.3, tokens: 1.3, blocks: 1.1}
        mining-blocks: 2
      dragon:
        display: "&#FF4444Infernal Dragon"
        icon: {material: FIRE_CHARGE, model: "appleprison:pet_dragon", custom-model-data: 9205, name: "&#FF4444Infernal Dragon"}
        head-texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTFkZmQ1NjIzM2U5OWQ2MzAyZDU4YjU3ZWZlMzRkYWU1NzEwY2EyMzQ3NzA2ZGI4YmM4ZDI1YjdlM2RhZjQ2MiJ9fX0="
        bonuses: {money: 1.4, tokens: 1.35, gems: 1.2}
        mining-blocks: 3
      warden:
        display: "&#00B894Deep Warden"
        icon: {material: ECHO_SHARD, model: "appleprison:pet_warden", custom-model-data: 9206, name: "&#00B894Deep Warden"}
        head-texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZDc2N2E2YTBjY2UwYTQ3NDg5N2Q2YWZkMDk0OGE1NDYwMTM2YWFiYzVlZjdjYTk1MGM1ZDA3ODY2NDIzZWI2NSJ9fX0="
        bonuses: {tokens: 1.45, gems: 1.35, procs: 1.15}
        mining-blocks: 3

---

| [← Previous: orbs.yml](File-orbs-yml.md) | Page 102 of 120 · Default files | [Next: pickaxe.yml →](File-pickaxe-yml.md) |
|:---|:---:|---:|
