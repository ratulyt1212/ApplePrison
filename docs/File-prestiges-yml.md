| [← Previous: pickaxe.yml](File-pickaxe-yml.md) | Page 104 of 120 · Default files | [Next: privatemines.yml →](File-privatemines-yml.md) |
|:---|:---:|---:|

# Infinite, formula based prestiges.
    enabled: true
    max-prestige: 100000
    # Reaching the last rank is needed once before prestiging.
    require-max-rank: true
    # Reset the rank to the first one on every prestige (turn on for "rank A-Z again" style servers).
    reset-rank: false
    # Currencies set to 0 on prestige.
    reset-currencies: []
    currency: money
    # Cost to go from {prestige} to the next one. Variables: prestige
    cost: "100000000 * pow(1.08, prestige)"
    # Ask for confirmation before /prestige.
    confirm: false
    # Most prestiges done by one /maxprestige.
    max-prestige-per-command: 10000
    # {prestige} = number, {color} = colour of the highest tier reached below.
    display: "{color}✦{prestige}"
    display-tiers:
      0: "<muted>"
      10: "<highlight>"
      50: "<gold>"
      100: "<error>"
      250: "<light_purple>"
      500: "<aqua>"
      1000: "<brand>"
    broadcast-every: 25
    sound: "ui.toast.challenge_complete 1 1"
    rewards:
      # Commands every N prestiges. {player} {prestige}
      every:
        10: ["tokens give {player} 25000"]
        50: ["gems give {player} 500"]
      # Commands at an exact prestige.
      at:
        100: ["[broadcast]<gold><bold>{player}</bold> reached prestige 100!"]

---

| [← Previous: pickaxe.yml](File-pickaxe-yml.md) | Page 104 of 120 · Default files | [Next: privatemines.yml →](File-privatemines-yml.md) |
|:---|:---:|---:|
