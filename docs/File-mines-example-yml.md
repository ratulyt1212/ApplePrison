| [← Previous: vouchers.yml](File-vouchers-yml.md) | Page 120 of 120 · Default files | End of the wiki → |
|:---|:---:|---:|

# Example mine file (this file named "example" is never loaded). Mines are normally created in-game:
    #   /mine wand  ->  select two corners  ->  /mine create a  ->  /mine panel a
    display-name: "<green>Mine A"
    world: world
    min: {x: 0, y: 40, z: 0}
    max: {x: 30, y: 70, z: 30}
    spawn: {world: world, x: 15.5, y: 71, z: -2.5, yaw: 0, pitch: 20}
    # block: weight (relative chance)
    palette:
      STONE: 60
      COAL_ORE: 25
      IRON_ORE: 10
      GOLD_ORE: 5
    # Optional sell prices for this mine only (otherwise mining.yml prices are used).
    prices:
      GOLD_ORE: 40
    reset:
      interval: 600       # seconds, 0 = only by percent
      percent: 75         # reset when this much is mined, 0 = never
      mode: GRADUAL       # GRADUAL or INSTANT
    access:
      permission: ""
      rank: a             # minimum rank id (prestiged players always have access)
      prestige: 0
    effects: ["haste:1", "night_vision:0"]
    fly: false
    hologram:
      enabled: true
      location: {world: world, x: 15.5, y: 74, z: -2.5}

---

| [← Previous: vouchers.yml](File-vouchers-yml.md) | Page 120 of 120 · Default files | End of the wiki → |
|:---|:---:|---:|
