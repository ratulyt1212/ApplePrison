| [← Previous: milestones.yml](File-milestones-yml.md) | Page 94 of 120 · Default files | [Next: mines.yml →](File-mines-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison - Mine Bosses (/mineboss)
    # A prison has pickaxes, not swords, so a mine boss is a MINING RACE.
    # Every block broken in a mine (by hand, enchants, bombs, autominers, robots, pets...) fills that mine's boss
    # meter. When it is full a boss appears and starts mining the mine itself: it walks over the mine, swings its
    # pickaxe and breaks blocks. It never attacks and weapons do nothing to it.
    #   - players race it: every block they mine counts (damage-per-block), glowing weak-spot blocks count a lot
    #   - if the players finish first the boss crumbles and everyone is rewarded by their share
    #   - if the boss finishes its own share first it wins and leaves with the loot
    #   - it uses abilities: it hardens (your blocks count less), heals and grows new weak spots
    #   - on a private mine it gets faster and the race gets longer with the mine's level (size + tier upgrades)
    # It only mines while someone is in the mine to race it. Meter progress survives restarts.
    # ==============================================================================

    # Which mines have a boss meter.
    mines:
      public: true
      private: true
      # Mine names that never get bosses.
      disabled: []

    # Blocks needed for a boss. A number or a formula; "volume" is the number of blocks in the mine,
    # e.g. "volume * 3" for three full mines worth of blocks.
    threshold: "25000"

    # Per-mine settings by mine name (public or private). Every key is optional:
    #   enabled: false          turn bosses off (or on) for this mine only
    #   threshold: "10000"      blocks needed in this mine (number or formula)
    #   bosses: [cave_brute]    only these boss types can spawn here
    mine-overrides: {}

    # Minutes a boss stays before it sinks back into the stone (a boss type can set its own time-limit-minutes).
    time-limit-minutes: 10

    # Race progress for every normal block players mine in its mine (a boss type can set its own).
    damage-per-block: 1

    # The boss's side of the race (a boss type can override any of these under "race:").
    race:
      # Minutes the boss needs to finish the race on its own at level 0. Keep it under the time limit.
      finish-minutes: 6
      # Each private mine level makes the boss this much faster (0.15 = +15% per level)...
      speed-per-level: 0.15
      # ...and the race (its health) this much longer (0.25 = +25% per level).
      health-per-level: 0.25
      # Blocks per second it walks around the mine.
      walk-speed: 2.5
      # Real blocks it breaks every 0.1s at most (the look of it); the rest of its speed still counts.
      max-visible-breaks: 3

    # Weak spots: blocks swapped into random places in the mine while a boss is up. They sparkle.
    # Pick a block your mines never use, so normal blocks never count as weak spots.
    weak-spots:
      block: RAW_GOLD_BLOCK
      # how many are hidden when the boss rises (a boss type can set its own)
      amount: 6
      # percent of the boss's max health each one takes
      damage-percent: 5

    # Who is rewarded when a boss crumbles ({damage} below means mining done on the boss):
    #   everyone-in-mine - every player in the mine at that moment plus everyone who mined it, {share} is 1
    #   damagers         - only players who mined it, {share} is 1
    #   damage-split     - only players who mined it, {share} is their part of the work (0.0 - 1.0)
    # Use {share} in amounts to split rewards, e.g. "[give] tokens 50000 * {share}".
    share-mode: everyone-in-mine
    # damagers / damage-split: players under this percent of the total work get nothing.
    min-damage-percent: 1

    announce:
      # Also tell players outside the mine.
      server-wide-spawn: false
      server-wide-defeat: true

    # Sounds: "<sound key> <volume> <pitch>". Leave empty for none.
    sounds:
      spawn: "entity.wither.spawn 0.7 1.2"
      defeat: "ui.toast.challenge_complete 0.8 1"
      escape: "entity.enderman.teleport 1 0.6"
      weak-spot: "block.amethyst_block.break 1 0.6"

    bossbar:
      # The bar fills with the players' progress.
      # {boss} {you} (players %) {boss-percent} {boss-mined} {health} (left for players) {max} {speed} (boss blocks/s)
      # {level} {time} {mine}
      title: "{boss} &8• &#80FF00You {you}% &8vs &#FF6B6BBoss {boss-percent}% &8• &f{time}"
      overlay: NOTCHED_10

    # Blocks of slack around the mine before a boss is put back at its spawn point.
    leash-margin: 3
    # Players this far from the boss (and inside the mine) see its ability messages.
    target-radius: 32
    # Fireworks when a boss crumbles (they never hurt players).
    death-fireworks: 3

    # ------------------------------------------------------------------------------
    # Boss types. A random one is picked by weight (or from the mine's "bosses" list).
    #   entity            any living mob type, used as a statue (no players)
    #   health            length of the race in blocks at level 0 (our own pool, can go past the vanilla 1024 cap)
    #   race              finish-minutes / speed-per-level / health-per-level / walk-speed overrides
    #   damage-per-block  overrides the global value for this boss
    #   weak-spots        block / amount / damage-percent overrides for this boss
    #   scale             size (1 = normal)
    #   equipment         helmet / chestplate / leggings / boots / hand / offhand, item format like items.yml
    #   abilities         run on a cooldown (seconds) while players are in the mine. Types:
    #                       SHIELD  duration, multiplier - mining does only multiplier x damage until it ends
    #                               or someone mines a weak spot
    #                       HEARTS  amount - hides more weak spots
    #                       HEAL    percent of max health
    #                     every ability may also have "message" and "sound".
    #   rewards           action lines for every rewarded player: {share} {damage} {percent} {player} {boss} {mine} {rank}
    #   top-rewards       extra actions for the top 3 miners
    #   drops             rare drops rolled for every rewarded player: chance (percent), name, actions, announce
    # ------------------------------------------------------------------------------
    bosses:
      cave_brute:
        name: "&#FF8A00Cave Brute"
        entity: HUSK
        weight: 50
        health: 2500
        scale: 2.2
        glowing: true
        bossbar-color: YELLOW
        equipment:
          hand:
            material: IRON_PICKAXE
          helmet:
            material: IRON_HELMET
        abilities:
          harden:
            type: SHIELD
            cooldown: 30
            duration: 8
            multiplier: 0.25
            sound: "block.anvil.land 0.6 0.6"
            message: "&#FF8A00{boss} &7hardens! Mining does less until someone breaks a &#FFD000weak spot&7."
          veins:
            type: HEARTS
            cooldown: 45
            amount: 3
            sound: "block.amethyst_block.chime 1 0.8"
            message: "&#FF8A00{boss} &7cracks: &#FFD0003 new weak spots &7glow in the mine!"
        rewards:
          - "[give] tokens 25000 * {share}"
          - "[give] money 2m * {share}"
        top-rewards:
          1: ["[give] gems 50", "[message] &#FFD000You mined the most! &f+50 Gems"]
          2: ["[give] gems 25"]
          3: ["[give] gems 10"]
        drops:
          token-cache:
            name: "&#5DDCFFToken Cache"
            chance: 10
            announce: true
            actions: ["[give] tokens 100000"]

      bone_warden:
        name: "&#C77DFFBone Warden"
        entity: WITHER_SKELETON
        weight: 35
        health: 5000
        scale: 2.0
        glowing: true
        bossbar-color: PURPLE
        time-limit-minutes: 12
        race:
          finish-minutes: 5
        weak-spots:
          amount: 8
        equipment:
          hand:
            material: NETHERITE_PICKAXE
          chestplate:
            material: NETHERITE_CHESTPLATE
        abilities:
          harden:
            type: SHIELD
            cooldown: 25
            duration: 10
            multiplier: 0.2
            sound: "block.anvil.land 0.6 0.5"
            message: "&#C77DFF{boss} &7turns to bone-hard stone! Find a &#FFD000weak spot&7."
          mend:
            type: HEAL
            cooldown: 40
            percent: 6
            message: "&#C77DFF{boss} &7draws power from the stone and heals!"
            sound: "block.beacon.power_select 1 1.4"
          veins:
            type: HEARTS
            cooldown: 40
            amount: 4
            message: "&#C77DFF{boss} &7cracks: new weak spots glow in the mine!"
        rewards:
          - "[give] tokens 50000 * {share}"
          - "[give] money 5m * {share}"
        top-rewards:
          1: ["[give] gems 100"]
          2: ["[give] gems 50"]
          3: ["[give] gems 25"]
        drops:
          gem-pouch:
            name: "&#80FF00Gem Pouch"
            chance: 5
            announce: true
            actions: ["[give] gems 500"]

      stone_colossus:
        name: "&#FF6B6BStone Colossus"
        entity: IRON_GOLEM
        weight: 15
        health: 10000
        scale: 1.8
        glowing: true
        bossbar-color: RED
        time-limit-minutes: 15
        race:
          finish-minutes: 4
        damage-per-block: 1.5
        weak-spots:
          amount: 10
          damage-percent: 4
        abilities:
          harden:
            type: SHIELD
            cooldown: 20
            duration: 12
            multiplier: 0.15
            sound: "entity.iron_golem.repair 1 0.5"
            message: "&#FF6B6B{boss} &7covers itself in iron! Break a &#FFD000weak spot &7to crack it."
          mend:
            type: HEAL
            cooldown: 60
            percent: 5
          veins:
            type: HEARTS
            cooldown: 35
            amount: 5
            message: "&#FF6B6B{boss} &7shakes the mine: &#FFD000new weak spots &7appear!"
        rewards:
          - "[give] tokens 120000 * {share}"
          - "[give] money 15m * {share}"
        top-rewards:
          1: ["[give] gems 250", "[booster] tokens 2 15m"]
          2: ["[give] gems 120"]
          3: ["[give] gems 60"]
        drops:
          colossus-heart:
            name: "&#FF6B6BColossus Heart"
            chance: 2
            announce: true
            actions: ["[give] gems 2500", "[booster] money 2 30m"]

---

| [← Previous: milestones.yml](File-milestones-yml.md) | Page 94 of 120 · Default files | [Next: mines.yml →](File-mines-yml.md) |
|:---|:---:|---:|
