| [← Previous: bombs.yml](File-bombs-yml.md) | Page 79 of 120 · Default files | [Next: casino.yml →](File-casino-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison — World Bosses Configuration
    # Set spawn locations in-game with /boss setlocation <id>.
    # Abilities: shockwave, meteor_strike, frost_nova, soul_drain, lightning_storm
    # ==============================================================================
    min-players: 1

    bosses:
      rotten-king:
        name: "<dark_red><bold>The Rotten King"
        entity: ZOMBIE
        icon: ZOMBIE_HEAD
        health: 1000
        damage: 10
        speed: 0.27
        knockback-resistance: 0.6
        scale: 1.35
        first-spawn-minutes: 10
        respawn-minutes: 60
        bossbar-radius: 48
        bossbar-color: RED
        leash: 24
        ability-interval-seconds: 12
        ability-damage: 6.0
        abilities: [shockwave, soul_drain]
        equipment:
          helmet: { material: NETHERITE_HELMET, glow: true }
          chestplate: { material: NETHERITE_CHESTPLATE, glow: true }
          hand: { material: NETHERITE_AXE, glow: true }
        phases:
          50:
            damage-multiplier: 1.35
            speed-multiplier: 1.20
            sound: ENTITY_ENDER_DRAGON_GROWL
            particle: SOUL_FIRE_FLAME
            message: "&#FF6B6B[BOSS] {boss} &7entered &#FF6B6BPhase 2 &8(Enraged at {percent}% HP)!"
        location: null
        rewards:
          min-damage-percent: 2
          top:
            1: ["gems give {player} 1000", "[message]<gold>You dealt the most damage ({percent}%)!"]
            2: ["gems give {player} 500"]
            3: ["gems give {player} 250"]
          participation: ["tokens give {player} 25000"]

      crimson-warden:
        name: "<red><bold>Crimson Warden"
        entity: WITHER_SKELETON
        icon: WITHER_SKELETON_SKULL
        health: 1024
        damage: 14
        speed: 0.29
        knockback-resistance: 0.75
        scale: 1.45
        first-spawn-minutes: 25
        respawn-minutes: 90
        bossbar-radius: 56
        bossbar-color: PURPLE
        leash: 28
        ability-interval-seconds: 10
        ability-damage: 8.0
        abilities: [meteor_strike, lightning_storm]
        equipment:
          helmet: { material: GOLDEN_HELMET, glow: true }
          hand: { material: NETHERITE_SWORD, glow: true }
        phases:
          70:
            damage-multiplier: 1.25
            speed-multiplier: 1.15
            sound: ENTITY_WITHER_SPAWN
            particle: FLAME
            message: "&#FF6B6B[BOSS] {boss} &7ignited &#FFD000Infernal Phase &8({percent}% HP)!"
          35:
            damage-multiplier: 1.55
            speed-multiplier: 1.30
            sound: ENTITY_LIGHTNING_BOLT_THUNDER
            particle: DRAGON_BREATH
            message: "&#FF6B6B[BOSS] {boss} &7unleashed &#FF6B6BFinal Fury &8({percent}% HP)!"
        location: null
        rewards:
          min-damage-percent: 2
          top:
            1: ["gems give {player} 2000", "[message]<gold>You dealt the most damage ({percent}%)!"]
            2: ["gems give {player} 1000"]
            3: ["gems give {player} 500"]
          participation: ["tokens give {player} 50000"]

      frost-colossus:
        name: "<aqua><bold>Frost Colossus"
        entity: IRON_GOLEM
        icon: PACKED_ICE
        health: 1024
        damage: 12
        speed: 0.24
        knockback-resistance: 0.9
        scale: 1.3
        first-spawn-minutes: 40
        respawn-minutes: 120
        bossbar-radius: 48
        bossbar-color: BLUE
        leash: 24
        ability-interval-seconds: 14
        ability-damage: 5.5
        abilities: [frost_nova, shockwave]
        phases:
          50:
            damage-multiplier: 1.30
            speed-multiplier: 1.20
            sound: BLOCK_GLASS_BREAK
            particle: SNOWFLAKE
            message: "&#5DDCFF[BOSS] {boss} &7froze the arena &#5DDCFF({percent}% HP)!"
        location: null
        rewards:
          min-damage-percent: 2
          top:
            1: ["gems give {player} 1500", "[message]<aqua>You dealt the most damage ({percent}%)!"]
            2: ["gems give {player} 750"]
            3: ["gems give {player} 350"]
          participation: ["tokens give {player} 40000"]

---

| [← Previous: bombs.yml](File-bombs-yml.md) | Page 79 of 120 · Default files | [Next: casino.yml →](File-casino-yml.md) |
|:---|:---:|---:|
