| [← Previous: quests.yml](File-quests-yml.md) | Page 107 of 120 · Default files | [Next: ranks.yml →](File-ranks-yml.md) |
|:---|:---:|---:|

# Timed raffle. The winner gets winner-share-percent of the pool; the rest leaves the economy.
    auto-start: true
    currency: tokens
    ticket-price: 5000
    round-minutes: 30
    pause-minutes: 5
    winner-share-percent: 70
    limits:
      per-player: 100
      capacity: 10000
      # accounts from the same IP share the per-player limit (bypass: appleprison.raffle.bypass)
      count-alts-by-ip: true
    menu:
      title: "<dark_gray>Raffle"

---

| [← Previous: quests.yml](File-quests-yml.md) | Page 107 of 120 · Default files | [Next: ranks.yml →](File-ranks-yml.md) |
|:---|:---:|---:|
