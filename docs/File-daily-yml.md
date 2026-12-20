| [← Previous: currencies.yml](File-currencies-yml.md) | Page 83 of 120 · Default files | [Next: dashboard.yml →](File-dashboard-yml.md) |
|:---|:---:|---:|

# Daily login rewards. Claim once per day with /daily; missing a day resets the streak. Days repeat after the last one.
    timezone: UTC
    menu:
      title: "<dark_gray>Daily rewards"
    days:
      1: ["tokens give {player} 5000"]
      2: ["money give {player} 1000000"]
      3: ["tokens give {player} 15000"]
      4: ["gems give {player} 50"]
      5: ["bomb give {player} small 2"]
      6: ["autominer voucher {player} 30m"]
      7: ["gems give {player} 250", "multiplier booster {player} tokens 2 30m"]
    descriptions:
      1: ["<yellow>5,000 tokens"]
      2: ["<green>$1M"]
      3: ["<yellow>15,000 tokens"]
      4: ["<aqua>50 gems"]
      5: ["<red>2 small bombs"]
      6: ["<gold>30m autominer"]
      7: ["<aqua>250 gems", "<gold>x2 token booster (30m)"]

---

| [← Previous: currencies.yml](File-currencies-yml.md) | Page 83 of 120 · Default files | [Next: dashboard.yml →](File-dashboard-yml.md) |
|:---|:---:|---:|
