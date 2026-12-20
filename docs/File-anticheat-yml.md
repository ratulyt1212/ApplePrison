| [← Previous: items.yml](File-items-yml.md) | Page 71 of 120 · Default files | [Next: armor.yml →](File-armor-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    #  ApplePrison  |  Prison AntiCheat & Staff Configuration (100% Editable)
    # ==============================================================================

    min-tps: 18.0
    max-ping: 600
    shadow-mode: false
    vl-decay-per-minute: 3.0
    skip-worlds: []

    alerts:
      min-vl: 1.0
      cooldown-millis: 1200
      console: true
      format: "&#FF6B6B&lAC &8┃ &f{player} &7flagged &#FFD700{check} &8(VL: &c{vl}&8) &8• &7{detail}"

    checks:
      fastbreak:
        enabled: true
        mitigate: true
        max-per-second: 120
        punish-vl: 60
        punish-command: "[kick]"
      nuker:
        enabled: true
        mitigate: true
        max-angle: 120.0
        punish-vl: 50
        punish-command: "[kick]"
      autoclicker:
        enabled: true
        mitigate: false
        max-cps: 25
        hard-max-cps: 40
        sustained-seconds: 3
        ignore-mine-clicks: true
        consistency-check: true
        sample-size: 20
        min-stddev-ms: 4.5
        punish-vl: 60
        punish-command: "[kick]"
      reach:
        enabled: true
        mitigate: true
        max-reach: 4.5
        punish-vl: 30
        punish-command: "[kick]"
      killaura:
        enabled: true
        mitigate: true
        max-targets-per-tick: 1
        punish-vl: 30
        punish-command: "[kick]"
      fly:
        enabled: true
        mitigate: true
        max-air-ticks: 30
        punish-vl: 50
        punish-command: "[kick]"
      speed:
        enabled: true
        mitigate: true
        base-max-per-move: 1.15
        punish-vl: 50
        punish-command: "[kick]"

    presence-check:
      enabled: true
      after-minutes: 25
      random-extra-minutes: 15
      break-minutes: 3
      reopen-seconds: 3
      alert-after-fails: 3

    menu:
      title: "<dark_gray>Are you there?"

    staff:
      chat-format: "&#4ECDC4&lSTAFF &8┃ &f{player}&7: &f{message}"
      report-format: "&#FFD700&lREPORT &8┃ &f{reporter} &7reported &#FF6B6B{target}&7: &f{reason}"
      freeze-quit-commands:
        - "ban {player} Logged out while frozen!"

---

| [← Previous: items.yml](File-items-yml.md) | Page 71 of 120 · Default files | [Next: armor.yml →](File-armor-yml.md) |
|:---|:---:|---:|
