| [← Previous: blackmarket.yml](File-blackmarket-yml.md) | Page 78 of 120 · Default files | [Next: bosses.yml →](File-bosses-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    #  ApplePrison  |  Throwable Mine Bombs (100% Editable)
    #  Give with /bomb give <player> <type> [amount] or buy via /bombs
    # ==============================================================================

    max-blocks: 15000
    hologram-countdown: true
    trigger-on-drop: false

    bombs:
      small:
        radius: 3
        shape: SPHERE
        fuse-ticks: 40
        throw-velocity: 1.1
        cooldown-seconds: 3
        apply-pickaxe-enchants: true
        drop-sound: entity.snowball.throw
        explode-sound: entity.generic.explode
        particle: SMOKE
        shop:
          currency: tokens
          cost: 25000
        item:
          material: FIRE_CHARGE
          model: "appleprison:small_bomb"
          custom-model-data: 9102
          name: "<red><bold>Small Bomb"
          lore:
            - "<gray>Radius: <white>{radius} <dark_gray>({shape})"
            - "<gray>Fuse: <white>{fuse}s"
            - ""
            - "<yellow>Right-click to throw"
          glow: true
      large:
        radius: 6
        shape: SPHERE
        fuse-ticks: 50
        throw-velocity: 1.0
        cooldown-seconds: 5
        apply-pickaxe-enchants: true
        drop-sound: entity.snowball.throw
        explode-sound: entity.generic.explode
        particle: FLAME
        shop:
          currency: tokens
          cost: 120000
        item:
          material: TNT
          model: "appleprison:large_bomb"
          custom-model-data: 9103
          name: "<dark_red><bold>Large Bomb"
          lore:
            - "<gray>Radius: <white>{radius} <dark_gray>({shape})"
            - "<gray>Fuse: <white>{fuse}s"
            - ""
            - "<yellow>Right-click to throw"
          glow: true
      apple:
        radius: 9
        shape: SPHERE
        fuse-ticks: 60
        throw-velocity: 0.9
        cooldown-seconds: 10
        apply-pickaxe-enchants: true
        drop-sound: entity.snowball.throw
        explode-sound: entity.generic.explode
        particle: CRIT
        shop:
          currency: gems
          cost: 500
        item:
          material: APPLE
          model: "appleprison:apple_bomb"
          custom-model-data: 9101
          name: "<gradient:#ff4b4b:#ff9a3c><bold>Apple Bomb"
          lore:
            - "<gray>Radius: <white>{radius} <dark_gray>({shape})"
            - "<gray>Fuse: <white>{fuse}s"
            - ""
            - "<yellow>Right-click to throw"
          glow: true

---

| [← Previous: blackmarket.yml](File-blackmarket-yml.md) | Page 78 of 120 · Default files | [Next: bosses.yml →](File-bosses-yml.md) |
|:---|:---:|---:|
