| [← Previous: momentum.yml](File-momentum-yml.md) | Page 99 of 120 · Default files | [Next: mutations.yml →](File-mutations-yml.md) |
|:---|:---:|---:|

# How multiplier sources combine.
    #   ADDITIVE:       1 + (a-1) + (b-1)   -> x1.5 and x2.0 give x2.5
    #   MULTIPLICATIVE: a * b              -> x1.5 and x2.0 give x3.0
    # Targets are currency ids plus: blocks (counted blocks), xp (pickaxe xp), procs (enchant activation chance).
    stacking: ADDITIVE

    # Hard cap on the final total multiplier per target (factor boosters included). 0 or missing = no cap.
    caps:
      money: 50
      tokens: 25
      gems: 10
      blocks: 10
      xp: 10
      procs: 3
      passxp: 2.5

    # Permission/rank groups. The best matching group per target applies. Works great with LuckPerms groups.
    permission-multipliers:
      vip:
        permission: appleprison.multiplier.vip
        money: 1.25
        tokens: 1.1
      mvp:
        permission: appleprison.multiplier.mvp
        money: 1.5
        tokens: 1.25
        gems: 1.1

    # Permanent bonuses from progression. Variables: prestige, rebirth, rank
    prestige-bonus:
      money: "1 + prestige * 0.002"
      tokens: "1 + prestige * 0.001"
    rebirth-bonus:
      tokens: "1 + rebirth * 0.25"
      gems: "1 + rebirth * 0.1"

    # How long a computed multiplier is cached per player (milliseconds).
    cache-millis: 1500

    # Booster items (/multiplier booster <player> <target> <multiplier> <time> [amount] [factor]).
    # Add 'factor' to give a multiplicative booster: it multiplies the whole income (x2 doubles everything) instead of
    # being added to the other boosts.
    boosters:
      # A second booster of the same target waits until the running one ends instead of overlapping.
      queue: true
      item:
        material: EXPERIENCE_BOTTLE
        model: "appleprison:booster"
        custom-model-data: 9305
        name: "<gold><bold>x{multiplier} {target} Booster"
        lore:
          - "<gray>Duration: <white>{time}"
          - ""
          - "<yellow>Right-click to activate"
        glow: true
      # Item used for factor boosters (optional, falls back to item).
      factor-item:
        material: DRAGON_BREATH
        model: "appleprison:factor_booster"
        custom-model-data: 9306
        name: "<light_purple><bold>x{multiplier} {target} Factor Booster"
        lore:
          - "<gray>Multiplies <white>all</white> your {target} income"
          - "<gray>Duration: <white>{time}"
          - ""
          - "<yellow>Right-click to activate"
        glow: true

---

| [← Previous: momentum.yml](File-momentum-yml.md) | Page 99 of 120 · Default files | [Next: mutations.yml →](File-mutations-yml.md) |
|:---|:---:|---:|
