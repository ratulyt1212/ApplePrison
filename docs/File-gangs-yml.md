| [← Previous: events.yml](File-events-yml.md) | Page 88 of 120 · Default files | [Next: history.yml →](File-history-yml.md) |
|:---|:---:|---:|

name-regex: "[A-Za-z0-9_]{3,16}"
    max-tag-length: 6
    max-members: 5
    invite-expire-seconds: 120
    top-update-seconds: 60
    rally-seconds: 60
    friendly-fire: false
    broadcast-create: true
    restricted-names:
      - "admin"
      - "staff"
      - "owner"
    create-cost: {currency: money, amount: 1000000}
    levels:
      max-level: 100
      base-xp: 250
      curve-exponent: 1.35
      kill-xp: 25
    diplomacy:
      max-allies: 3
      max-rivals: 3
      rival-xp-multiplier: 1.5
    bounty:
      currency: money
      min-amount: 100000
      claim-cut-percent: 25.0
      claim-xp: 100
      anti-farm-same-ip: true
      anti-farm-cooldown-seconds: 180
    bank:
      currencies: [money, tokens, gems]
      # Which role may withdraw from the bank: MEMBER, OFFICER or LEADER
      withdraw-role: LEADER
      # Gang value gained per deposited unit of a currency.
      value-per-deposit:
        gems: 1
    menu:
      title: "<dark_gray>Gang » {gang}"
    # Upgrades are paid from the gang bank. target "members" adds member slots, any other target
    # (a currency, blocks, xp, procs) adds a multiplier for all members: value is the bonus (0.05 = +5%).
    upgrades:
      members:
        display: "<yellow>Member slots"
        icon: PLAYER_HEAD
        max-level: 5
        currency: money
        cost: "5000000 * pow(2, level)"
        target: members
        value: "level"
      tokens:
        display: "<yellow>Token boost"
        icon: SUNFLOWER
        max-level: 10
        currency: tokens
        cost: "250000 * pow(1.8, level)"
        target: tokens
        value: "level * 0.05"
      money:
        display: "<green>Money boost"
        icon: GOLD_INGOT
        max-level: 10
        currency: money
        cost: "10000000 * pow(1.8, level)"
        target: money
        value: "level * 0.05"
      procs:
        display: "<light_purple>Enchant luck"
        icon: AMETHYST_SHARD
        max-level: 5
        currency: gems
        cost: "5000 * pow(2, level)"
        target: procs
        value: "level * 0.03"

---

| [← Previous: events.yml](File-events-yml.md) | Page 88 of 120 · Default files | [Next: history.yml →](File-history-yml.md) |
|:---|:---:|---:|
