| [← Previous: raffle.yml](File-raffle-yml.md) | Page 108 of 120 · Default files | [Next: rebirths.yml →](File-rebirths-yml.md) |
|:---|:---:|---:|

# Ranks in order. The first rank is where new players start. cost uses settings.currency unless a rank sets its own.
    settings:
      currency: money
      # Ranks get pricier after prestiging. Variables: prestige, rebirth, rank
      cost-multiplier: "1 + prestige * 0.05"
      broadcast: false
      sound: "entity.player.levelup 1 1.4"
    menu:
      title: "<dark_gray>Ranks"
      rows: 6
      previous-slot: 45
      next-slot: 53
      max-rankup-slot: 49
      content-slots: [10,11,12,13,14,15,16,19,20,21,22,23,24,25,28,29,30,31,32,33,34,37,38,39,40,41,42,43]
      filler: {material: BLACK_STAINED_GLASS_PANE, name: " "}
      max-rankup-button: {material: EMERALD_BLOCK, name: "<success><bold>MAX RANKUP", lore: ["<muted>Rank up as far as you can afford"]}
      icons:
        completed: {material: LIME_STAINED_GLASS_PANE, name: "{rank}", lore: ["<success>Completed"]}
        current: {material: YELLOW_STAINED_GLASS_PANE, name: "{rank}", lore: ["<highlight>Your rank"], glow: true}
        next: {material: ORANGE_STAINED_GLASS_PANE, name: "{rank}", lore: ["<muted>Cost: {cost}", "", "<highlight>Click to rank up"]}
        locked: {material: RED_STAINED_GLASS_PANE, name: "{rank}", lore: ["<muted>Cost: {cost}", "<error>Locked"]}
    ranks:
      a:
        display: "<dark_gray>[<muted>A<dark_gray>]"
        cost: 0
      b:
        display: "<dark_gray>[<muted>B<dark_gray>]"
        cost: 2500
        commands: []
      c:
        display: "<dark_gray>[<white>C<dark_gray>]"
        cost: 3875
        commands: []
      d:
        display: "<dark_gray>[<white>D<dark_gray>]"
        cost: 6006
        commands: []
      e:
        display: "<dark_gray>[<success>E<dark_gray>]"
        cost: 9310
        commands: []
      f:
        display: "<dark_gray>[<success>F<dark_gray>]"
        cost: 14430
        commands: []
      g:
        display: "<dark_gray>[<dark_green>G<dark_gray>]"
        cost: 22367
        commands: []
      h:
        display: "<dark_gray>[<dark_green>H<dark_gray>]"
        cost: 34668
        commands: []
      i:
        display: "<dark_gray>[<aqua>I<dark_gray>]"
        cost: 53736
        commands: []
      j:
        display: "<dark_gray>[<aqua>J<dark_gray>]"
        cost: 83290
        commands: []
      k:
        display: "<dark_gray>[<dark_aqua>K<dark_gray>]"
        cost: 129100
        commands: []
      l:
        display: "<dark_gray>[<dark_aqua>L<dark_gray>]"
        cost: 200105
        commands: []
      m:
        display: "<dark_gray>[<blue>M<dark_gray>]"
        cost: 310162
        commands: []
      n:
        display: "<dark_gray>[<blue>N<dark_gray>]"
        cost: 480751
        commands: []
      o:
        display: "<dark_gray>[<light_purple>O<dark_gray>]"
        cost: 745164
        commands: []
      p:
        display: "<dark_gray>[<light_purple>P<dark_gray>]"
        cost: 1155005
        commands: []
      q:
        display: "<dark_gray>[<dark_purple>Q<dark_gray>]"
        cost: 1790257
        commands: []
      r:
        display: "<dark_gray>[<dark_purple>R<dark_gray>]"
        cost: 2774899
        commands: []
      s:
        display: "<dark_gray>[<highlight>S<dark_gray>]"
        cost: 4301093
        commands: []
      t:
        display: "<dark_gray>[<highlight>T<dark_gray>]"
        cost: 6666695
        commands: []
      u:
        display: "<dark_gray>[<gold>U<dark_gray>]"
        cost: 10333377
        commands: []
      v:
        display: "<dark_gray>[<gold>V<dark_gray>]"
        cost: 16016734
        commands: []
      w:
        display: "<dark_gray>[<error>W<dark_gray>]"
        cost: 24825938
        commands: []
      x:
        display: "<dark_gray>[<error>X<dark_gray>]"
        cost: 38480204
        commands: []
      y:
        display: "<dark_gray>[<dark_red>Y<dark_gray>]"
        cost: 59644317
        commands: []
      z:
        display: "<dark_gray>[<brand>Z<dark_gray>]"
        cost: 92448691
        commands: []

---

| [← Previous: raffle.yml](File-raffle-yml.md) | Page 108 of 120 · Default files | [Next: rebirths.yml →](File-rebirths-yml.md) |
|:---|:---:|---:|
