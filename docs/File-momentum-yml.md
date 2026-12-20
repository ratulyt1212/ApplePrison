| [← Previous: modifiers.yml](File-modifiers-yml.md) | Page 98 of 120 · Default files | [Next: multipliers.yml →](File-multipliers-yml.md) |
|:---|:---:|---:|

# Mining momentum: keep mining to climb tiers, stop and it decays.
    gain-per-block: 1
    scale-by-blocks: false
    grace-seconds: 3

    # Decay mode:
    #   "smooth"    - subtracts decay-per-second every second after grace-seconds
    #   "tier-step" - drops one tier every decay-interval-seconds after grace-seconds
    decay-mode: "smooth"
    decay-per-second: 8
    decay-interval-seconds: 5
    max: 1500

    bossbar:
      enabled: true
      default-color: "YELLOW"
      default-overlay: "PROGRESS"
      warmup-title: "&#FF8A00ᴍᴏᴍᴇɴᴛᴜᴍ &8• &7Warming Up &8(&#FFD000{value}&7/&f{next}&8)"
      default-title: "&#FF8A00ᴍᴏᴍᴇɴᴛᴜᴍ &8• {level} &8(&#FFD000{value}&7/&f{max}&8)"

    levels:
      warm:
        required: 100
        name: "&#FFD000Warm"
        bonuses: {tokens: 1.05}
        bossbar:
          color: "YELLOW"
          overlay: "NOTCHED_6"
          title: "&#FF8A00ᴍᴏᴍᴇɴᴛᴜᴍ &8• &#FFD000Warm &8(&#FFD000{value}&7/&f{next}&8) &8• &#80FF00{bonuses}"
        sound: "entity.experience_orb.pickup 0.7 1.1"
      hot:
        required: 400
        name: "&#FF8A00Hot"
        bonuses: {tokens: 1.1, money: 1.05}
        bossbar:
          color: "YELLOW"
          overlay: "NOTCHED_10"
          title: "&#FF8A00ᴍᴏᴍᴇɴᴛᴜᴍ &8• &#FF8A00Hot &8(&#FFD000{value}&7/&f{next}&8) &8• &#80FF00{bonuses}"
        sound: "entity.experience_orb.pickup 0.8 1.3"
      blazing:
        required: 900
        name: "&#FF6B6BBlazing"
        bonuses: {tokens: 1.2, money: 1.1, procs: 1.05}
        bossbar:
          color: "RED"
          overlay: "NOTCHED_12"
          title: "&#FF8A00ᴍᴏᴍᴇɴᴛᴜᴍ &8• &#FF6B6BBlazing &8(&#FFD000{value}&7/&f{next}&8) &8• &#80FF00{bonuses}"
        sound: "entity.player.levelup 0.7 1.2"
      inferno:
        required: 1400
        name: "&#FF4B4BInferno"
        bonuses: {tokens: 1.35, money: 1.2, procs: 1.1}
        bossbar:
          color: "RED"
          overlay: "NOTCHED_20"
          title: "&#FF8A00ᴍᴏᴍᴇɴᴛᴜᴍ &8• &#FF4B4BInferno &8(&#FFD000{value}&7/&f{max}&8) &8• &#80FF00{bonuses}"
        sound: "entity.player.levelup 0.9 1.4"

---

| [← Previous: modifiers.yml](File-modifiers-yml.md) | Page 98 of 120 · Default files | [Next: multipliers.yml →](File-multipliers-yml.md) |
|:---|:---:|---:|
