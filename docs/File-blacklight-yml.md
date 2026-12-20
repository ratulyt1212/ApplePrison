| [← Previous: battlepass.yml](File-battlepass-yml.md) | Page 76 of 120 · Default files | [Next: blackmarket.yml →](File-blackmarket-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    #  Black-Light Event - private mines only
    #  Every few days, at night, private mines go dark: ores glow through the walls,
    #  every sell price is multiplied and creatures crawl out of the dark.
    # ==============================================================================

    # How the cycle is counted:
    #   "game-days" - Minecraft days (full world time / 24000). The clock world is the private-mine world unless
    #                 clock-world is set. When that world has doDaylightCycle off (the private-mine world does),
    #                 ApplePrison counts its own in-game days instead (20 real minutes each, saved across restarts).
    #   "real-days" - real calendar days, from start-time to end-time on the server clock.
    schedule: "game-days"
    every-days: 20

    # game-days: the night window in world ticks (13000 = dusk, 23000 = sunrise).
    night-start: 13000
    night-end: 23000
    clock-world: ""

    # real-days: 24h clock, may wrap past midnight. Leave timezone empty for the server's own zone (e.g. "Europe/Berlin").
    start-time: "21:00"
    end-time: "06:00"
    timezone: ""

    # How long /blacklight start runs.
    force-duration-minutes: 10

    prices:
      # Every sell price inside private mines is multiplied by this while the event runs.
      multiplier: 2.5

    # Extra multipliers while inside a private mine during the event (currency ids, blocks, procs, xp...).
    # 1 = no change. Example: tokens: 1.5
    multipliers:
      tokens: 1.0

    darkness:
      enabled: true
      # Any potion effect key: darkness, blindness...
      effect: "darkness"
      amplifier: 0
      # Shows the night sky to players inside (client-side only, reset when they leave).
      player-time:
        enabled: true
        time: 18000

    ore-glow:
      enabled: true
      # Outlines are only visible to the player they belong to.
      radius: 10
      max: 60
      # material: glow colour (#RRGGBB). Only these blocks glow.
      colors:
        COAL_ORE: "#3A3A3A"
        DEEPSLATE_COAL_ORE: "#3A3A3A"
        IRON_ORE: "#D8AF93"
        DEEPSLATE_IRON_ORE: "#D8AF93"
        COPPER_ORE: "#E07A4F"
        GOLD_ORE: "#FFD000"
        DEEPSLATE_GOLD_ORE: "#FFD000"
        REDSTONE_ORE: "#FF3030"
        LAPIS_ORE: "#3A6BFF"
        DIAMOND_ORE: "#5DECF5"
        DEEPSLATE_DIAMOND_ORE: "#5DECF5"
        EMERALD_ORE: "#30FF70"
        DEEPSLATE_EMERALD_ORE: "#30FF70"
        NETHER_QUARTZ_ORE: "#F5F0E8"
        ANCIENT_DEBRIS: "#B44CFF"

    bossbar:
      enabled: true
      color: "PURPLE"
      title: "&#B44CFFʙʟᴀᴄᴋ-ʟɪɢʜᴛ &8• &fEnds in &#E0B0FF{time} &8• &#80FF00x{prices} prices"

    sounds:
      start: "entity.wither.ambient 0.6 0.5"
      end: "block.beacon.deactivate 0.8 0.7"
      enter: "ambient.cave 0.8 0.8"

    mobs:
      # Mob waves inside private mines. Owners can switch them off for their own mine in /blacklight.
      enabled: true
      max-per-mine: 6
      per-wave: 2
      interval-seconds: 20
      # The private-mine world is PEACEFUL (hostile mobs can't exist there). During an event with mobs it is set to this
      # difficulty (EASY, NORMAL or HARD) and put back to PEACEFUL afterwards. Natural mob spawning stays off.
      difficulty: NORMAL
      # Max health override, 0 = vanilla.
      health: 0
      # entity type: reward actions on kill ({mob} = mob name). Vanilla drops and XP are always removed.
      types:
        ZOMBIE:
          - "[give] tokens 250"
        SPIDER:
          - "[give] tokens 300"
        SKELETON:
          - "[give] tokens 400"
          - "[give] gems 1 %chance:10"

---

| [← Previous: battlepass.yml](File-battlepass-yml.md) | Page 76 of 120 · Default files | [Next: blackmarket.yml →](File-blackmarket-yml.md) |
|:---|:---:|---:|
