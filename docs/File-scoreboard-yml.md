| [← Previous: robots.yml](File-robots-yml.md) | Page 111 of 120 · Default files | [Next: settings.yml →](File-settings-yml.md) |
|:---|:---:|---:|

# ApplePrison sidebar scoreboard.
    # Every line and title takes MiniMessage (<gold>, <gradient:...>), legacy (&6) colours,
    # ApplePrison placeholders (%appleprison_rank%, %appleprison_balance_tokens%...) and PlaceholderAPI ones.
    # Up to 15 lines per board. Players hide it with /scoreboard (permission appleprison.scoreboard.use).

    # How often lines refresh, in ticks (20 = 1 second). A board may set its own update-interval-ticks.
    update-interval-ticks: 20
    # Whether new players see the scoreboard before they toggle it.
    default-shown: true
    # Hide the red score numbers on the right (Minecraft 1.20.3+ clients).
    hide-numbers: true
    # Worlds where no ApplePrison scoreboard is shown (so another plugin's board can show there).
    disabled-worlds: []

    # The highest priority board whose worlds and permission match a player is shown.
    #   worlds: []           empty = every world
    #   permission: ""       empty = everyone
    #   title: one line, or a list of frames that cycle every title-interval-ticks
    #   enabled: false       turns a board off without deleting it
    boards:
      default:
        priority: 0
        worlds: []
        permission: ""
        title-interval-ticks: 10
        title:
          - "<gradient:#ff4d4d:#ffb347><bold>ApplePrison</bold></gradient>"
          - "<gradient:#ffb347:#ff4d4d><bold>ApplePrison</bold></gradient>"
        lines:
          - "<dark_gray><st>                    </st>"
          - "<white><bold>%player_name%</bold>"
          - "<gray>Rank <white>%appleprison_rank%"
          - "<gray>Prestige <white>%appleprison_prestige%"
          - "<gray>Rebirth <white>%appleprison_rebirth%"
          - " "
          - "<green>$ <white>%appleprison_balance_money%"
          - "<aqua>⛁ <white>%appleprison_balance_tokens%"
          - "<light_purple>◆ <white>%appleprison_balance_gems%"
          - " "
          - "<gray>Rankup <white>%appleprison_rankup_progress%%"
          - "<gray>Pickaxe <white>Lv %appleprison_pickaxe_level%"
          - "<gray>Gang <white>%appleprison_gang%"
          - "<dark_gray><st>                    </st>"
          - "<gray>play.yourserver.net"
      private-mine:
        priority: 10
        worlds: [appleprison_pmines]
        permission: ""
        title: "<gold><bold>Private Mine"
        lines:
          - "<dark_gray><st>                    </st>"
          - "<gray>Mine <white>%appleprison_mine_name%"
          - "<gray>Rank <white>%appleprison_rank%"
          - " "
          - "<green>$ <white>%appleprison_balance_money%"
          - "<aqua>⛁ <white>%appleprison_balance_tokens%"
          - " "
          - "<yellow>/pm <gray>to manage your mine"
          - "<dark_gray><st>                    </st>"
      staff:
        enabled: false
        priority: 100
        worlds: []
        permission: "appleprison.scoreboard.staff"
        title: "<red><bold>Staff"
        lines:
          - "<gray>Online <white>%server_online%"
          - "<gray>TPS <white>%server_tps_1%"

---

| [← Previous: robots.yml](File-robots-yml.md) | Page 111 of 120 · Default files | [Next: settings.yml →](File-settings-yml.md) |
|:---|:---:|---:|
