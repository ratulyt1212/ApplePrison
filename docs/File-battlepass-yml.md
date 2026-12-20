| [← Previous: autominer.yml](File-autominer-yml.md) | Page 75 of 120 · Default files | [Next: blacklight.yml →](File-blacklight-yml.md) |
|:---|:---:|---:|

# Battle pass.
    # season.mode fixed:   change season.id to start a new season (everyone starts from tier 0).
    # season.mode monthly: a new season starts by itself on the 1st of every month (season id = 2026-12).
    #   Each month can have its own rewards: put a file battlepass/<yyyy-MM>.yml with a "tiers:" section (same keys as
    #   below) in the plugin folder; months without a file use the tiers below.
    # Rewards are action lines: commands, [item] <items.yml id>, [give] currency amount, [booster] ..., [message] ...
    season:
      mode: fixed
      id: season-1
      name: "<brand><bold>Harvest Season</bold></brand>"
      # Name of monthly seasons. {month} {year}
      monthly-name: "<brand><bold>{month} Pass</bold></brand>"
      timezone: UTC
      reset-premium: true
    premium-permission: appleprison.battlepass.premium
    xp:
      per-block: 0.02
      daily-mining-cap: 8000
      daily-enchant-cap: 12000
      count-nuke: false
      per-rankup: 10
      per-prestige: 25
      per-rebirth: 250
    tiers:
      count: 50
      # XP needed for each tier. Variable: tier
      xp-per-tier: "1500 + tier * 250"
      # Tiers without their own reward use these. {amount} comes from the *-amount formula, {tier} is the tier.
      default-free: ["tokens give {player} {amount}"]
      default-free-amount: "tier * 2500"
      default-premium: ["gems give {player} {amount}"]
      default-premium-amount: "tier * 20"
      # You can configure any tier either as a simple command list OR as a full custom reward section (name, material, glow, lore, commands).
      free:
        5:
          name: '&#4ECDC4&lᴛᴏᴋᴇɴ ɴᴏᴛᴇ'
          material: PAPER
          glow: true
          lore:
            - '&#4ECDC4ɪɴꜰᴏ'
            - '&8┃ &fTrack: &#5DDCFFFree'
            - '&8┃ &fTier: &#FFD000#5'
            - '&8┃ &fStatus: {state}'
            - ''
            - '&#80FF00ʀᴇᴡᴀʀᴅ'
            - '&8┃ &fGrants a &#4ECDC4Token Note'
          commands:
            - '[item] token-note'
        10: ["bomb give {player} small 3"]
        25: ["autominer voucher {player} 1h"]
        40: ["[item] orchard-boots"]
        50: ["robots give {player} iron"]
      premium:
        10:
          name: '&#FFD700&l2x ᴛᴏᴋᴇɴ ʙᴏᴏꜱᴛᴇʀ &7(30m)'
          material: EXPERIENCE_BOTTLE
          glow: true
          lore:
            - '&#FFD700ɪɴꜰᴏ'
            - '&8┃ &fTrack: &#FFD700Premium'
            - '&8┃ &fTier: &#FFD000#10'
            - '&8┃ &fStatus: {state}'
            - ''
            - '&#80FF00ʀᴇᴡᴀʀᴅ'
            - '&8┃ &f2x Tokens Booster (30m)'
          commands:
            - 'multiplier booster {player} tokens 2 30m'
        25: ["pets give {player} hedgehog"]
        35: ["[item] crimson-plate"]
        45: ["[item] harvest-crown"]
        50: ["pickaxe skin {player} golden", "[broadcast]<gold>{player} completed the premium pass!"]
    menu:
      title: "<dark_gray>{season}"

---

| [← Previous: autominer.yml](File-autominer-yml.md) | Page 75 of 120 · Default files | [Next: blacklight.yml →](File-blacklight-yml.md) |
|:---|:---:|---:|
