| [← Previous: bosses.yml](File-bosses-yml.md) | Page 80 of 120 · Default files | [Next: collections.yml →](File-collections-yml.md) |
|:---|:---:|---:|

# Gambling. Payouts are exact transfers: multipliers never apply to bets or winnings.
    currencies: [money, tokens, gems]
    coinflip:
      min-bet: 1000
      max-bet: 0            # 0 = no limit
      tax-percent: 5        # taken from the pot (money sink)
      expire-minutes: 60    # unanswered flips are refunded
      broadcast: true
      broadcast-win-above: 1000000000
      animation: true
    house:
      enabled: true
      win-chance: 47.5      # percent, max 50
      min-bet: 100
      max-bet: 10000000
      cooldown-seconds: 3
    menu:
      title: "<dark_gray>Coinflips"

---

| [← Previous: bosses.yml](File-bosses-yml.md) | Page 80 of 120 · Default files | [Next: collections.yml →](File-collections-yml.md) |
|:---|:---:|---:|
