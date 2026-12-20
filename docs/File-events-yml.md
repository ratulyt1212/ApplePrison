| [← Previous: enchants.yml](File-enchants-yml.md) | Page 87 of 120 · Default files | [Next: gangs.yml →](File-gangs-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison - Server-Wide & Unique Packet-Based Events (/events)
    # ==============================================================================
    # Event types:
    #   BOOST           - Server-wide multiplier boost (tokens, gems, money, blocks, xp, procs)
    #   MINING_CONTEST  - Competitive timed mining race with Top 3 + participation rewards
    #   METEOR_SHOWER   - Packet-only falling meteor strikes around active miners with loot drops
    #   RESONANCE_CHAIN - Personal mining combo chain with rising packet chimes & scaling bonus
    #   FEVER_WAVE      - Cooperative server-wide block goal that triggers global Fever Waves
    #
    # stacking: MULTIPLY (two x2 events -> x4) or HIGHEST (strongest applies)
    stacking: MULTIPLY

    scheduler:
      enabled: false
      mode: ROTATION        # ROTATION (weighted random) or SEQUENTIAL
      interval-seconds: 3600
      min-players: 3
      pool: []              # empty = every enabled event

    events:
      token-rush:
        type: BOOST
        display: "<highlight><bold>Token Rush"
        description: "All token earnings are doubled server-wide!"
        icon: SUNFLOWER
        duration: 1800
        weight: 10
        effects: {tokens: 2.0}
        particle: CRIT
        bossbar: {enabled: true, color: YELLOW, overlay: PROGRESS, title: "<highlight><bold>Token Rush</bold> <white>x{multiplier} tokens <muted>({time})"}
        start:
          broadcast: "<prefix>{event} <muted>started! Tokens are doubled for 30 minutes."
          title: "{event}"
          subtitle: "<white>x2 tokens"
          sound: "entity.player.levelup 1 1.2"
        end:
          broadcast: "<prefix>{event} <muted>is over."

      gem-shower:
        type: BOOST
        display: "<aqua><bold>Gem Shower"
        description: "All gem earnings are doubled server-wide!"
        icon: EMERALD
        duration: 1200
        weight: 6
        effects: {gems: 2.0}
        particle: END_ROD
        bossbar: {enabled: true, color: BLUE, overlay: PROGRESS, title: "<aqua><bold>Gem Shower</bold> <white>x{multiplier} gems <muted>({time})"}
        start: {broadcast: "<prefix>{event} <muted>started! Double gems!", title: "{event}", subtitle: "<white>x2 gems", sound: "block.amethyst_block.chime 1 1"}
        end: {broadcast: "<prefix>{event} <muted>is over."}

      harvest-festival:
        type: BOOST
        display: "<success><bold>Harvest Festival"
        description: "Double money and x1.5 block value across all mines!"
        icon: GOLD_INGOT
        duration: 1800
        weight: 8
        effects: {money: 2.0, blocks: 1.5}
        particle: HAPPY_VILLAGER
        bossbar: {enabled: true, color: GREEN, overlay: PROGRESS, title: "<success><bold>Harvest Festival</bold> <white>x2 money, x1.5 blocks <muted>({time})"}
        start: {broadcast: "<prefix>{event} <muted>started!", title: "{event}", subtitle: "<white>x2 money", sound: "entity.player.levelup 1 1"}
        end: {broadcast: "<prefix>{event} <muted>is over."}

      lucky-hour:
        type: BOOST
        display: "<light_purple><bold>Lucky Hour"
        description: "Pickaxe enchants activate 1.5x more often!"
        icon: BLAZE_POWDER
        duration: 3600
        weight: 4
        effects: {procs: 1.5}
        particle: WITCH
        bossbar: {enabled: true, color: PURPLE, overlay: NOTCHED_10, title: "<light_purple><bold>Lucky Hour</bold> <white>x{multiplier} enchant chance <muted>({time})"}
        start: {broadcast: "<prefix>{event} <muted>started! Enchants activate more often.", title: "{event}", subtitle: "<white>x1.5 enchant chance", sound: "entity.illusioner.cast_spell 1 1"}
        end: {broadcast: "<prefix>{event} <muted>is over."}

      pickaxe-training:
        type: BOOST
        display: "<gold><bold>Pickaxe Training"
        description: "Earn double Pickaxe XP while mining!"
        icon: EXPERIENCE_BOTTLE
        duration: 1800
        weight: 6
        effects: {xp: 2.0}
        particle: ENCHANT
        bossbar: {enabled: true, color: RED, overlay: PROGRESS, title: "<gold><bold>Pickaxe Training</bold> <white>x2 pickaxe xp <muted>({time})"}
        start: {broadcast: "<prefix>{event} <muted>started! Double pickaxe xp.", title: "{event}", subtitle: "<white>x2 pickaxe xp", sound: "block.anvil.use 0.6 1.4"}
        end: {broadcast: "<prefix>{event} <muted>is over."}

      orchard-blitz:
        type: MINING_CONTEST
        display: "<gold><bold>Orchard Blitz"
        description: "Competitive mining race! Top 3 miners win huge rewards."
        icon: GOLDEN_PICKAXE
        duration: 600
        weight: 5
        effects: {blocks: 1.25}
        particle: FLAME
        contest:
          min-score: 50
          participation-rewards: {tokens: 2500, gems: 25}
          rewards:
            1: {tokens: 25000, gems: 250, money: 1000000}
            2: {tokens: 15000, gems: 150, money: 500000}
            3: {tokens: 7500, gems: 75, money: 250000}
        bossbar: {enabled: true, color: YELLOW, overlay: NOTCHED_10, title: "<gold><bold>Orchard Blitz</bold> <white>Leader: <yellow>{leader} <muted>({time})"}
        start:
          broadcast: "<prefix>{event} <muted>started! Mine the most blocks in 10 minutes to win!"
          title: "{event}"
          subtitle: "<yellow>Mining Contest Started!"
          sound: "entity.ender_dragon.growl 0.8 1.2"
        end:
          broadcast: "<prefix>{event} <muted>ended! Thanks for competing!"

      apple-meteor-shower:
        type: METEOR_SHOWER
        display: "<red><bold>Apple Meteor Shower"
        description: "Packet-based meteors strike near active miners with bonus loot!"
        icon: FIRE_CHARGE
        duration: 900
        weight: 5
        effects: {tokens: 1.25}
        meteor:
          chance: 0.14
          cooldown-seconds: 6
          rewards: {tokens: 1500, gems: 15}
          sound: "entity.firework_rocket.blast 0.9 0.8"
        bossbar: {enabled: true, color: RED, overlay: PROGRESS, title: "<red><bold>Apple Meteor Shower</bold> <white>Packet Meteors Active <muted>({time})"}
        start:
          broadcast: "<prefix>{event} <muted>started! Golden meteors are raining down in the mines!"
          title: "{event}"
          subtitle: "<red>Mine to summon Meteor Strikes!"
          sound: "entity.blaze.shoot 0.8 1.0"
        end:
          broadcast: "<prefix>{event} <muted>has cleared from the skies."

      crystal-resonance:
        type: RESONANCE_CHAIN
        display: "<light_purple><bold>Crystal Resonance"
        description: "Keep mining to build a Resonance Combo up to 5x for bonus loot!"
        icon: AMETHYST_SHARD
        duration: 900
        weight: 5
        effects: {gems: 1.25}
        resonance:
          chance: 0.25
          max-combo: 5
          combo-window-seconds: 5
          base-rewards: {tokens: 400, gems: 5}
          sound: "block.amethyst_cluster.hit 1.0 1.2"
        bossbar: {enabled: true, color: PURPLE, overlay: NOTCHED_6, title: "<light_purple><bold>Crystal Resonance</bold> <white>Build Mining Combos! <muted>({time})"}
        start:
          broadcast: "<prefix>{event} <muted>started! Chain blocks fast to stack Resonance!"
          title: "{event}"
          subtitle: "<light_purple>Keep mining to stack up to 5x!"
          sound: "block.amethyst_block.resonate 1.0 1.2"
        end:
          broadcast: "<prefix>{event} <muted>resonance faded."

      core-overdrive:
        type: FEVER_WAVE
        display: "<aqua><bold>Core Overdrive"
        description: "Server-wide mining goal! Every Fever Wave showers all active miners!"
        icon: BEACON
        duration: 1200
        weight: 4
        effects: {xp: 1.5}
        fever:
          threshold: 1000
          rewards: {tokens: 5000, gems: 40}
          sound: "entity.firework_rocket.twinkle 1.0 1.2"
        bossbar: {enabled: true, color: BLUE, overlay: NOTCHED_12, title: "<aqua><bold>Core Overdrive</bold> <white>Wave #{waves}: <aqua>{progress}/{threshold} <muted>({time})"}
        start:
          broadcast: "<prefix>{event} <muted>started! Work together to trigger Fever Waves!"
          title: "{event}"
          subtitle: "<aqua>Cooperative Server Fever!"
          sound: "block.beacon.activate 1.0 1.2"
        end:
          broadcast: "<prefix>{event} <muted>powered down after <white>{waves} <muted>Fever Waves!"

---

| [← Previous: enchants.yml](File-enchants-yml.md) | Page 87 of 120 · Default files | [Next: gangs.yml →](File-gangs-yml.md) |
|:---|:---:|---:|
