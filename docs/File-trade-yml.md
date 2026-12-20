| [← Previous: tournaments.yml](File-tournaments-yml.md) | Page 117 of 120 · Default files | [Next: vaults.yml →](File-vaults-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison — Player Trade & Jackpot Arena (/trade, /jackpot)
    # ==============================================================================
    # Note: PvP Coinflip (/cf, /coinflip) is configured in casino.yml and linked
    # directly from the Trade & Arena Hub!

    trade:
      request-timeout-seconds: 60
      countdown-seconds: 3
      max-distance: 0            # 0 = cross-world / unlimited distance
      blacklisted-materials:
        - BEDROCK
        - BARRIER
        - COMMAND_BLOCK
      currencies:
        tokens:
          display: "&#FFD000Tokens"
          icon: SUNFLOWER
          step: 1000
          shift-step: 25000
        gems:
          display: "&#00E5FFGems"
          icon: EMERALD
          step: 100
          shift-step: 2500
        money:
          display: "&#80FF00Money"
          icon: GOLD_INGOT
          step: 10000
          shift-step: 250000

    jackpot:
      enabled: true
      currency: tokens
      min-bet: 1000
      max-bet: 10000000
      tax-percent: 5.0
      round-seconds: 60
      quick-bets:
        - 5000
        - 25000
        - 100000
        - 500000

---

| [← Previous: tournaments.yml](File-tournaments-yml.md) | Page 117 of 120 · Default files | [Next: vaults.yml →](File-vaults-yml.md) |
|:---|:---:|---:|
