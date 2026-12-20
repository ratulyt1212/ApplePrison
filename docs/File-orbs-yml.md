| [← Previous: mutations.yml](File-mutations-yml.md) | Page 101 of 120 · Default files | [Next: pets.yml →](File-pets-yml.md) |
|:---|:---:|---:|

# ═══════════════════════════════════════════════════════════════════════════
    # ApplePrison — Mine Powerup Orbs Configuration
    # ═══════════════════════════════════════════════════════════════════════════

    menu:
      use-dialog: true

    # Set true when ApplePrison-Java.zip is hosted & loaded by players
    use-custom-model: false

    spawn:
      # How often the spawner checks active mines (120s = 2 minutes)
      interval-seconds: 120
      # Chance (0.0 - 1.0) per interval to spawn an orb in an active mine
      chance: 0.45
      # How long an unclaimed orb remains before despawning
      despawn-seconds: 90
      # Maximum concurrent orbs per mine
      max-per-mine: 1
      # Only spawn orbs in mines that have a player nearby
      only-when-players-nearby: true
      nearby-radius: 96.0

    types:
      proc-boost:
        enabled: true
        display-name: "&#FFD000⚡ 2x Proc Chance Orb"
        description: "Doubles all enchant proc chances for 30s"
        effect: PROC_BOOST
        material: NETHER_STAR
        model: "appleprison:orb_proc_boost"
        custom-model-data: 9701
        glow-color: "#FFD000"
        particle: END_ROD
        sound: "entity.player.levelup 1 1.6"
        multiplier: 2.0
        duration-seconds: 30
        weight: 22

      token-frenzy:
        enabled: true
        display-name: "&#80FF00✦ Token Frenzy Orb"
        description: "Grants 2x Tokens earned while mining for 30s"
        effect: TOKEN_FRENZY
        material: SUNFLOWER
        model: "appleprison:orb_token_frenzy"
        custom-model-data: 9702
        glow-color: "#80FF00"
        particle: HAPPY_VILLAGER
        sound: "entity.experience_orb.pickup 1 1.3"
        currency: tokens
        multiplier: 2.0
        duration-seconds: 30
        weight: 24

      gem-surge:
        enabled: true
        display-name: "&#22C55E❖ Gem Surge Orb"
        description: "Grants 2x Gems earned while mining for 30s"
        effect: TOKEN_FRENZY
        material: EMERALD
        glow-color: "#22C55E"
        particle: COMPOSTER
        sound: "block.amethyst_block.chime 1 1.4"
        currency: gems
        multiplier: 2.0
        duration-seconds: 30
        weight: 16

      xp-overdrive:
        enabled: true
        display-name: "&#B06AFF★ Pickaxe XP Overdrive"
        description: "Grants 3x Pickaxe XP for 45s"
        effect: XP_OVERDRIVE
        material: EXPERIENCE_BOTTLE
        glow-color: "#B06AFF"
        particle: ENCHANT
        sound: "entity.player.levelup 1 1.2"
        multiplier: 3.0
        duration-seconds: 45
        weight: 14

      mining-blitz:
        enabled: true
        display-name: "&#FF8A00☄ Mining Blitz Orb"
        description: "Grants Haste V, Speed II & 1.5x Procs for 25s"
        effect: HASTE_BLITZ
        material: BLAZE_POWDER
        glow-color: "#FF8A00"
        particle: FLAME
        sound: "entity.blaze.shoot 0.8 1.3"
        multiplier: 1.5
        duration-seconds: 25
        weight: 12

      instant-reset:
        enabled: true
        display-name: "&#5DDCFF❄ Instant Reset Orb"
        description: "Instantly refills the entire mine with fresh blocks"
        effect: INSTANT_RESET
        material: BEACON
        model: "appleprison:orb_instant_reset"
        custom-model-data: 9703
        glow-color: "#5DDCFF"
        particle: CLOUD
        sound: "entity.generic.explode 0.7 1.4"
        weight: 7

      jackpot-orb:
        enabled: true
        display-name: "&#FFD700♛ Jackpot Orb"
        description: "Instantly awards a massive +50K Token burst"
        effect: CURRENCY
        material: GOLD_BLOCK
        glow-color: "#FFD700"
        particle: TOTEM_OF_UNDYING
        sound: "ui.toast.challenge_complete 0.8 1.2"
        currency: tokens
        amount: 50000
        weight: 5

---

| [← Previous: mutations.yml](File-mutations-yml.md) | Page 101 of 120 · Default files | [Next: pets.yml →](File-pets-yml.md) |
|:---|:---:|---:|
