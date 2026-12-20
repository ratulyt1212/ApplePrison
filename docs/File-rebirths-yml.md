| [← Previous: ranks.yml](File-ranks-yml.md) | Page 109 of 120 · Default files | [Next: robots.yml →](File-robots-yml.md) |
|:---|:---:|---:|

# Rebirths: big resets with permanent rewards (see rebirth-bonus in multipliers.yml).
    enabled: true
    confirm: true
    none-display: "<muted>none"
    sound: "entity.ender_dragon.growl 0.6 1.2"
    rebirths:
      1:
        display: "<light_purple>❀ I"
        requirements: {prestige: 100}
        cost: {money: 0, tokens: 1000000}
        reset: {rank: true, prestige: true, currencies: [money]}
        commands: ["gems give {player} 1000"]
      2:
        display: "<light_purple>❀ II"
        requirements: {prestige: 150}
        cost: {tokens: 5000000}
        reset: {rank: true, prestige: true, currencies: [money]}
        commands: ["gems give {player} 2500"]
      3:
        display: "<light_purple>❀ III"
        requirements: {prestige: 200}
        cost: {tokens: 25000000}
        reset: {rank: true, prestige: true, currencies: [money]}
        commands: ["gems give {player} 5000"]
      4:
        display: "<dark_purple>❀ IV"
        requirements: {prestige: 300}
        cost: {tokens: 100000000}
        reset: {rank: true, prestige: true, currencies: [money]}
        commands: ["gems give {player} 10000"]
      5:
        display: "<brand>❀ V"
        requirements: {prestige: 500, rank: z}
        cost: {tokens: 500000000, gems: 50000}
        reset: {rank: true, prestige: true, currencies: [money]}
        commands: ["[broadcast]<gold>{player} reached the final rebirth!"]

---

| [← Previous: ranks.yml](File-ranks-yml.md) | Page 109 of 120 · Default files | [Next: robots.yml →](File-robots-yml.md) |
|:---|:---:|---:|
