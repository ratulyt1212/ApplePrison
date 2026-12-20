| [← Previous: multipliers.yml](File-multipliers-yml.md) | Page 100 of 120 · Default files | [Next: orbs.yml →](File-orbs-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison - Mine Mutations
    # Every so often one block type in a mine "mutates" for a few minutes. While it
    # lasts, mining that block in that mine can roll rare drops, pay extra currency,
    # sell for more and boost multipliers. Players in the mine see particles on the
    # mutated blocks and a countdown boss bar.
    # ==============================================================================

    schedule:
      # A timer fires at a random moment between these two values (minutes)...
      min-minutes: 20
      max-minutes: 40
      # ...and then a mutation starts with this % chance.
      chance: 75
      # How many mines may be mutated at the same time.
      max-concurrent: 2
      # Which mines can mutate on their own:
      #   ALL     - every mine
      #   PUBLIC  - only server mines
      #   PRIVATE - only private mines
      #   LIST    - only the mines named below
      eligible: PUBLIC
      mines:
        - a
        - b

    # Which kinds of breaks count as mining a mutated block.
    # PLAYER, ENCHANT, BOMB, NUKE, PET, API
    sources: [PLAYER, ENCHANT, BOMB, NUKE, PET]

    announce:
      # SERVER - everyone hears about it, MINE - only players inside that mine, NONE - silent
      scope: SERVER
      end-sound: "block.beacon.deactivate 1 1"
      # Played to a player each time they get a rare drop.
      find-sound: "entity.player.levelup 0.6 1.6"

    bossbar:
      enabled: true
      # {name} {block} {mine} {time} {color}
      title: "{name} &8• {color}{block} &8• &7{time} left"
      # PROGRESS, NOTCHED_6, NOTCHED_10, NOTCHED_12, NOTCHED_20
      overlay: NOTCHED_20

    particles:
      enabled: true
      # How often particles are drawn (ticks).
      interval-ticks: 10
      # Only blocks within this many blocks of a player get particles.
      radius: 12
      # Most particles one player gets per draw.
      max-per-player: 16
      # Random spots checked per player per draw (higher finds more blocks, costs more).
      samples: 160

    # Mutation types, picked by weight.
    #   color            - hex colour, used for dust particles and {color} in texts
    #   particle         - any Bukkit particle name (DUST uses the colour above)
    #   bar-color        - PINK, BLUE, RED, GREEN, YELLOW, PURPLE, WHITE
    #   sound            - played to announced players when it starts
    #   sell-multiplier  - sell price multiplier for the mutated block in that mine
    #   currency-per-block - extra currency for every mutated block mined
    #   multipliers      - multipliers for everyone mining in the mutated mine (blocks, tokens, money, gems, xp, procs...)
    #   drops            - rare drop table, rolled per mutated block:
    #       chance         - % per block (0.5 = one in 200)
    #       max-per-player - most times one player can get it per mutation (0 = no limit)
    #       display        - name shown in menus and the find message
    #       actions        - reward actions ([give], [item], [console], [message], [booster]...)
    types:
      glowing:
        name: "&#7CFF6B✦ Glowing"
        weight: 50
        duration-minutes: 5
        color: "#7CFF6B"
        particle: DUST
        bar-color: GREEN
        sound: "block.amethyst_block.chime 1 1.2"
        sell-multiplier: 1.5
        currency-per-block:
          tokens: 2
        multipliers: {}
        drops:
          token-cache:
            chance: 0.5
            max-per-player: 20
            display: "&#7CFF6BToken Cache"
            actions:
              - "[give] tokens 750"
      crystalline:
        name: "&#5DDCFF✦ Crystalline"
        weight: 30
        duration-minutes: 4
        color: "#5DDCFF"
        particle: END_ROD
        bar-color: BLUE
        sound: "block.amethyst_block.resonate 1 1"
        sell-multiplier: 2
        currency-per-block: {}
        multipliers:
          blocks: 1.25
        drops:
          gem-shard:
            chance: 0.25
            max-per-player: 15
            display: "&#5DDCFFGem Shard"
            actions:
              - "[give] gems 25"
          token-note:
            chance: 0.05
            max-per-player: 3
            display: "&#FFD000Token Note"
            actions:
              - "[item] token-note"
      infernal:
        name: "&#FF6B3D✦ Infernal"
        weight: 15
        duration-minutes: 3
        color: "#FF6B3D"
        particle: FLAME
        bar-color: RED
        sound: "entity.blaze.shoot 1 0.8"
        sell-multiplier: 1
        currency-per-block:
          money: 50
        multipliers:
          tokens: 1.5
        drops:
          booster:
            chance: 0.02
            max-per-player: 1
            display: "&#FF6B3D2x Token Booster (5m)"
            actions:
              - "[booster] tokens 2 5m"
      void:
        name: "&#B57CFF✦ Void-Touched"
        weight: 5
        duration-minutes: 2
        color: "#B57CFF"
        particle: REVERSE_PORTAL
        bar-color: PURPLE
        sound: "block.end_portal.spawn 0.6 1.4"
        sell-multiplier: 3
        currency-per-block:
          tokens: 5
        multipliers:
          tokens: 1.25
          blocks: 1.25
        drops:
          void-cache:
            chance: 0.1
            max-per-player: 5
            display: "&#B57CFFVoid Cache"
            actions:
              - "[give] tokens 5000"
              - "[give] gems 100"

---

| [← Previous: multipliers.yml](File-multipliers-yml.md) | Page 100 of 120 · Default files | [Next: orbs.yml →](File-orbs-yml.md) |
|:---|:---:|---:|
