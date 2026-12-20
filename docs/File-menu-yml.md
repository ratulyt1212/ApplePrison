| [← Previous: leaderboards.yml](File-leaderboards-yml.md) | Page 92 of 120 · Default files | [Next: milestones.yml →](File-milestones-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison — Customizable Player Hub (/menu, /hub, /prison)
    # ==============================================================================
    # Add, edit, remove, or rearrange any button below!
    # If "slot" is >= 0, it places the icon in that Chest GUI slot (0-53).
    # If "slot" is -1 (or omitted), entries flow into paged content slots automatically.
    # Supported placeholders in name/lore: PlaceholderAPI (%...%) + & / &#RRGGBB hex codes.

    use-dialog: true

    entries:
      mines:
        enabled: true
        slot: 10
        material: IRON_PICKAXE
        glow: false
        name: "&#5DDCFFᴍɪɴᴇꜱ"
        lore:
          - "&8┃ &7Teleport to available mines"
          - "&8┃ &fCommand: &#FFD000/mines"
          - ""
          - "&#80FF00➟ Click to open"
        command: "mines"
        require-module: "mines"

      enchants:
        enabled: true
        slot: 11
        material: ENCHANTED_BOOK
        glow: true
        name: "&#B36BFFᴘɪᴄᴋᴀxᴇ ᴇɴᴄʜᴀɴᴛꜱ"
        lore:
          - "&8┃ &7Upgrade & toggle your pickaxe enchants"
          - "&8┃ &fCommand: &#FFD000/enchants"
          - ""
          - "&#80FF00➟ Click to open"
        command: "enchants"
        require-module: "enchants"

      progression:
        enabled: true
        slot: 12
        material: EXPERIENCE_BOTTLE
        name: "&#FFD000ʀᴀɴᴋꜱ & ᴘʀᴇꜱᴛɪɢᴇ"
        lore:
          - "&8┃ &7View rankup, prestige & rebirth ladder"
          - "&8┃ &fCommand: &#FFD000/progression"
          - ""
          - "&#80FF00➟ Click to open"
        command: "progression"
        require-module: "progression"

      ascension:
        enabled: true
        slot: 13
        material: NETHER_STAR
        glow: true
        name: "&#B36BFFʀᴇʙɪʀᴛʜ ᴀꜱᴄᴇɴꜱɪᴏɴ"
        lore:
          - "&8┃ &7Permanent perks & artifacts unlocked on Rebirth"
          - "&8┃ &fPerks: &#80FF00%appleprison_ascension_perks% &8• &fArtifacts: &#00E5FF%appleprison_ascension_artifacts%"
          - ""
          - "&#80FF00➟ Click to open"
        command: "ascension"
        require-module: "ascension"

      private-mine:
        enabled: true
        slot: 14
        material: BEACON
        name: "&#00E5FFᴘʀɪᴠᴀᴛᴇ ᴍɪɴᴇ"
        lore:
          - "&8┃ &7Manage your personal private mine"
          - "&8┃ &fCommand: &#FFD000/pmine"
          - ""
          - "&#80FF00➟ Click to open"
        command: "pmine"
        require-module: "private-mines"

      milestones:
        enabled: true
        slot: 15
        material: EMERALD_BLOCK
        name: "&#FF8A00ɢʟᴏʙᴀʟ ᴍɪʟᴇꜱᴛᴏɴᴇꜱ"
        lore:
          - "&8┃ &fGoal: &#FFD000%appleprison_milestone_goal%"
          - "&8┃ &fProgress: &#80FF00%appleprison_milestone_blocks%&7/&f%appleprison_milestone_target% &7(%appleprison_milestone_percent%)"
          - ""
          - "&#80FF00➟ Click to open"
        command: "milestones"
        require-module: "milestones"

      trade-arena:
        enabled: true
        slot: 16
        material: GOLD_INGOT
        name: "&#00E5FFᴛʀᴀᴅᴇ & ᴄᴏɪɴꜰʟɪᴘ"
        lore:
          - "&8┃ &7Safe player trading, Coinflip (/cf) & Jackpot (/jp)"
          - "&8┃ &fJackpot Pot: &#FFD000%appleprison_jackpot_pot%"
          - ""
          - "&#80FF00➟ Click to open"
        command: "trade"
        require-module: "trade"

      battlepass:
        enabled: true
        slot: 19
        material: GOLDEN_APPLE
        name: "&#FF8A00ʙᴀᴛᴛʟᴇ ᴘᴀꜱꜱ"
        lore:
          - "&8┃ &fCurrent Tier: &#FFD000%appleprison_pass_tier%"
          - "&8┃ &7Complete challenges & claim rewards"
          - ""
          - "&#80FF00➟ Click to open"
        command: "pass"
        require-module: "battlepass"

      daily:
        enabled: true
        slot: 20
        material: CHEST
        name: "&#80FF00ᴅᴀɪʟʏ ʀᴇᴡᴀʀᴅꜱ"
        lore:
          - "&8┃ &fCurrent Streak: &#FFD000%appleprison_daily_streak% days"
          - ""
          - "&#80FF00➟ Click to claim"
        command: "daily"
        require-module: "daily-rewards"

      quests:
        enabled: true
        slot: 21
        material: COMPASS
        name: "&#5DDCFFǫᴜᴇꜱᴛꜱ & ᴍɪꜱꜱɪᴏɴꜱ"
        lore:
          - "&8┃ &7Complete mining quests for huge payouts"
          - ""
          - "&#80FF00➟ Click to open"
        command: "quests"
        require-module: "quests"

      jobs:
        enabled: true
        slot: 22
        material: DIAMOND_SHOVEL
        name: "&#FFD000ᴘʀɪꜱᴏɴ ᴊᴏʙꜱ"
        lore:
          - "&8┃ &7Join jobs to earn passive boosts & money"
          - ""
          - "&#80FF00➟ Click to open"
        command: "jobs"
        require-module: "jobs"

      pets:
        enabled: true
        slot: 23
        material: BONE
        name: "&#FF8A00ᴘᴇᴛꜱ"
        lore:
          - "&8┃ &7Equip & level up companion pets"
          - ""
          - "&#80FF00➟ Click to open"
        command: "pets"
        require-module: "pets"

      robots:
        enabled: true
        slot: 24
        material: IRON_GOLEM_SPAWN_EGG
        name: "&#00E5FFᴍɪɴɪɴɢ ʀᴏʙᴏᴛꜱ"
        lore:
          - "&8┃ &7Deploy automated mining robots"
          - ""
          - "&#80FF00➟ Click to open"
        command: "robots"
        require-module: "robots"

      shop:
        enabled: true
        slot: 25
        material: EMERALD
        name: "&#80FF00ᴛᴏᴋᴇɴ & ɢᴇᴍ ꜱʜᴏᴘ"
        lore:
          - "&8┃ &7Spend your hard-earned currencies"
          - ""
          - "&#80FF00➟ Click to open"
        command: "shop"
        require-module: "shop"

      vaults:
        enabled: true
        slot: 28
        material: ENDER_CHEST
        name: "&#B36BFFᴘʟᴀʏᴇʀ ᴠᴀᴜʟᴛꜱ"
        lore:
          - "&8┃ &7Store your extra gear safely"
          - ""
          - "&#80FF00➟ Click to open"
        command: "pv 1"
        require-module: "vaults"

      gangs:
        enabled: true
        slot: 29
        material: WHITE_BANNER
        name: "&#FFD000ɢᴀɴɢꜱ"
        lore:
          - "&8┃ &7Manage or join a prison gang"
          - ""
          - "&#80FF00➟ Click to open"
        command: "gang"
        require-module: "gangs"

      tournaments:
        enabled: true
        slot: 30
        material: DIAMOND_PICKAXE
        name: "&#FFD000ᴛᴏᴜʀɴᴀᴍᴇɴᴛꜱ"
        lore:
          - "&8┃ &7Live server mining competitions"
          - ""
          - "&#80FF00➟ Click to open"
        command: "tournament"
        require-module: "tournaments"

      orbs:
        enabled: true
        slot: 31
        material: SUNFLOWER
        name: "&#5DDCFFᴘᴏᴡᴇʀᴜᴘ ᴏʀʙꜱ"
        lore:
          - "&8┃ &7View mine orbs & their powerups"
          - ""
          - "&#80FF00➟ Click to open"
        command: "orbs"
        require-module: "orbs"

      events:
        enabled: true
        slot: 32
        material: FIREWORK_ROCKET
        name: "&#FF8A00ꜱᴇʀᴠᴇʀ ᴇᴠᴇɴᴛꜱ"
        lore:
          - "&8┃ &7View active boosters & frenzy events"
          - ""
          - "&#80FF00➟ Click to open"
        command: "events"
        require-module: "events"

      leaderboards:
        enabled: true
        slot: 33
        material: GOLD_BLOCK
        name: "&#FFD000ʟᴇᴀᴅᴇʀʙᴏᴀʀᴅꜱ"
        lore:
          - "&8┃ &7View top players across the server"
          - ""
          - "&#80FF00➟ Click to open"
        command: "top"
        require-module: "leaderboards"

      stats:
        enabled: true
        slot: 34
        material: BOOK
        name: "&#00E5FFʏᴏᴜʀ ꜱᴛᴀᴛꜱ"
        lore:
          - "&8┃ &7Inspect your blocks mined & playtime"
          - ""
          - "&#80FF00➟ Click to open"
        command: "stats"

---

| [← Previous: leaderboards.yml](File-leaderboards-yml.md) | Page 92 of 120 · Default files | [Next: milestones.yml →](File-milestones-yml.md) |
|:---|:---:|---:|
