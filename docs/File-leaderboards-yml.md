| [← Previous: jobs.yml](File-jobs-yml.md) | Page 91 of 120 · Default files | [Next: menu.yml →](File-menu-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison - Leaderboards Configuration
    # ==============================================================================

    # Number of top entries cached per leaderboard (minimum 3).
    size: 50

    # How often (in seconds) leaderboards are refreshed asynchronously (minimum 30).
    refresh-seconds: 60

    # Hologram display formatting (/top hologram <board|remove>)
    hologram:
      title: "&#FF8A00ᴛᴏᴘ {board}"
      line: "&7#{position} &f{player} &8• &#FFD000{value}"
      empty: "&7No entries yet."

    # Default icon for currency boards (currency_<id>) when no per-currency override is set.
    currency-icon: SUNFLOWER

    # Board definitions: enabled, display name, and icon material.
    # Currency boards are generated automatically as currency_<id> from currencies.yml,
    # and can be overridden here using their board id (e.g. currency_money).
    boards:
      prestige:
        enabled: true
        display: "Prestige"
        icon: NETHER_STAR
      rebirth:
        enabled: true
        display: "Rebirths"
        icon: TOTEM_OF_UNDYING
      rank:
        enabled: true
        display: "Rank"
        icon: LADDER
      blocks:
        enabled: true
        display: "Blocks Mined"
        icon: DIAMOND_PICKAXE
      gang:
        enabled: true
        display: "Gangs"
        icon: WHITE_BANNER
      currency_money:
        enabled: true
        display: "Money"
        icon: EMERALD
      currency_tokens:
        enabled: true
        display: "Tokens"
        icon: SUNFLOWER
      currency_gems:
        enabled: true
        display: "Gems"
        icon: DIAMOND

---

| [← Previous: jobs.yml](File-jobs-yml.md) | Page 91 of 120 · Default files | [Next: menu.yml →](File-menu-yml.md) |
|:---|:---:|---:|
