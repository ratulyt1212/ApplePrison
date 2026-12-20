| [← Previous: scoreboard.yml](File-scoreboard-yml.md) | Page 112 of 120 · Default files | [Next: shop.yml →](File-shop-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison - Player Settings Configuration (/settings)
    # ==============================================================================

    sounds:
      toggle-on: BLOCK_NOTE_BLOCK_PLING
      toggle-off: BLOCK_NOTE_BLOCK_BASS
      reset: ENTITY_EXPERIENCE_ORB_PICKUP

    settings:
      settings-header:
        enabled: true
        name: "Settings Summary Header"
        description: "Show the ON/OFF summary at the top of this menu"
        flag: "settings-show-header"
        inverted: false
        icon: PAPER
      actionbar:
        enabled: true
        name: "ActionBar Messages"
        description: "Show mining & progression updates above your hotbar"
        flag: "mute-actionbar"
        inverted: true
        icon: OAK_SIGN
      titles:
        enabled: true
        name: "Title Popups"
        description: "Show rankup, prestige, and event title popups"
        flag: "mute-title"
        inverted: true
        icon: NAME_TAG
      sounds:
        enabled: true
        name: "Sound Effects"
        description: "Play plugin sound effects on procs and actions"
        flag: "mute-sounds"
        inverted: true
        icon: NOTE_BLOCK
      enchant-msgs:
        enabled: true
        name: "Enchant Proc Messages"
        description: "Show chat messages when pickaxe enchants trigger"
        flag: "mute-enchant-msgs"
        inverted: true
        icon: ENCHANTED_BOOK
      enchant-fx:
        enabled: true
        name: "Enchant Animations & Particles"
        description: "Display enchant particles and visual effects"
        flag: "hide-enchant-effects"
        inverted: true
        icon: BLAZE_POWDER
      pet:
        enabled: true
        name: "Pet Companion Visibility"
        description: "Show your floating pet companion beside you"
        flag: null
        inverted: false
        icon: PLAYER_HEAD
      cf-broadcasts:
        enabled: true
        name: "CoinFlip Broadcasts"
        description: "See server-wide CoinFlip win & game broadcasts"
        flag: "mute-cf-broadcast"
        inverted: true
        icon: GOLD_INGOT
      dialogs:
        enabled: true
        name: "Native Dialogs"
        description: "ON = Native 1.21.6+ Dialogs, OFF = Chest GUIs"
        flag: "prefer-gui"
        inverted: true
        icon: COMPARATOR
      fair-details:
        enabled: true
        name: "Provably-Fair CoinFlip Details"
        description: "Show server/client seeds & hashes after CoinFlips"
        flag: "casino-fair"
        inverted: false
        icon: BOOK
      hide-maxed-enchants:
        enabled: true
        name: "Hide Maxed Enchants"
        description: "Hide finished enchants in the /enchant menu"
        flag: "hide-maxed-enchants"
        inverted: false
        icon: LIME_DYE
      popups:
        enabled: true
        name: "Floating Reward Popups"
        description: "Show packet-based floating reward & crit popups"
        flag: "mute-popups"
        inverted: true
        icon: FEATHER
      virtual-breaking:
        enabled: true
        name: "Packet Virtual Breaking"
        description: "Use ultra-smooth packet mining in compatible mines"
        flag: null
        inverted: false
        icon: DIAMOND_PICKAXE
      milestone-bar:
        enabled: true
        name: "Community Milestone BossBar"
        description: "Display the server-wide block goal BossBar"
        flag: "milestones-hide-bar"
        inverted: true
        icon: EMERALD_BLOCK
      momentum-hud:
        enabled: true
        name: "Momentum Streak BossBar"
        description: "Display your active mining Momentum combo bar"
        flag: null
        inverted: false
        icon: BLAZE_ROD
      pet-particles:
        enabled: true
        name: "Pet Aura Particles"
        description: "Display glowing particles around your active pet"
        flag: "hide-pet-particles"
        inverted: true
        icon: AMETHYST_SHARD
      trade-requests:
        enabled: true
        name: "Incoming Trade Requests"
        description: "Allow other players to send you /trade requests"
        flag: "trade-disabled"
        inverted: true
        icon: CHEST
      autosell:
        enabled: true
        name: "Auto-Sell Blocks"
        description: "Automatically sell mined blocks instead of storing them"
        flag: null
        inverted: false
        icon: EMERALD
      auto-rankup:
        enabled: true
        name: "Auto-Rankup"
        description: "Automatically purchase ranks while mining"
        flag: "auto-rankup"
        inverted: false
        icon: EXPERIENCE_BOTTLE
      auto-prestige:
        enabled: true
        name: "Auto-Prestige"
        description: "Automatically prestige when max rank is reached"
        flag: "auto-prestige"
        inverted: false
        icon: NETHER_STAR

---

| [← Previous: scoreboard.yml](File-scoreboard-yml.md) | Page 112 of 120 · Default files | [Next: shop.yml →](File-shop-yml.md) |
|:---|:---:|---:|
