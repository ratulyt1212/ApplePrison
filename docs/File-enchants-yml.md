| [← Previous: discord.yml](File-discord-yml.md) | Page 86 of 120 · Default files | [Next: events.yml →](File-events-yml.md) |
|:---|:---:|---:|

# Global enchant settings. Each enchant has its own file in enchants/.
    # Built-in types: vanilla, potion, fly, fortune, xp-boost, proc-booster, autosell, currency-finder, command, booster,
    # gang-value, explosive, layer, laser, drill, nuke, cluster-bomb, black-hole, meteor, lightning, tornado, lucky-block
    only-in-mines: true
    # Safety cap for one activation of an area enchant.
    max-blocks-per-activation: 20000
    # Concurrent visual animation & display entity caps (keeps 20+ players lag-free).
    max-animations-per-player: 12
    max-active-displays: 150
    # Most levels bought with one "max" click.
    max-levels-per-purchase: 100000
    # Buy as many levels as you can afford when you can't afford the full amount.
    buy-partial: true
    # Confirmation prompt when buying a large number of levels or "Buy Max".
    confirm-big-buy:
      enabled: true
      min-levels: 50
      confirm-max: true
    upgrade-sound: "block.enchantment_table.use 1 1.4"
    # Per-player price multiplier on every enchant level. Variables: prestige, rebirth, rank. Example: "1 + rebirth * 0.05"
    cost-multiplier: "1"
    # Per enchant file options:
    #   true-max-chance: 0.5        hard cap on the final chance, after every booster
    #   proc-every-blocks: "25000 - level * 10"   activate every N mined blocks instead of rolling a chance

    menu:
      use-dialog: true
      title: "<dark_gray>Enchants"
      rows: 6
      pickaxe-slot: 4
      # Enchants fill these slots in the order of their icon.slot value and are paged when there are more.
      content-slots: [9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31,32,33,34,35,36,37,38,39,40,41,42,43,44]
      previous-slot: 45
      next-slot: 53
      disenchant-slot: 48
      toggles-slot: 50
      amounts: {left: 1, right: 10, shift-left: 100}
      filler: {material: BLACK_STAINED_GLASS_PANE, name: " "}
      disenchant-button: {material: GRINDSTONE, name: "<error>Disenchant", lore: ["<muted>Remove levels for a partial refund"]}
      toggles-button: {material: COMPARATOR, name: "<highlight>Enchant settings", lore: ["<muted>Turn enchants or their messages off"]}
      icon:
        # {color} {name} {level} {max}
        name: "{color}{name} <dark_gray>[<white>{level}<dark_gray>/<muted>{max}<dark_gray>]"
        # {cost} {cost-left} {cost-right} {cost-shift} {left} {right} {shift} {chance} {required} {ascension} {max-ascension} {ascend-cost}
        lore:
          - ""
          - "&#4ECDC4ꜱᴛᴀᴛꜱ"
          - "&8┃ &fChance: &#80FF00{chance} &8({activations}x)"
          - "&8┃ &fNext Level: &#FFD000{cost}"
          - ""
          - "&#FFD000ᴜᴘɢʀᴀᴅᴇꜱ"
          - "&8┃ &fLeft &8(+{left}): &#FFD000{cost-left}"
          - "&8┃ &fRight &8(+{right}): &#FFD000{cost-right}"
          - "&8┃ &fShift-Left &8(+{shift}): &#FFD000{cost-shift}"
          - "&8┃ &fShift-Right: &#80FF00Buy Max"
          - "&8┃ &fMiddle-Click: &#4ECDC4Select Level"
        maxed-lore:
          - ""
          - "&#80FF00&lMAXED"
        locked-lore:
          - ""
          - "&#FF6B6Bʟᴏᴄᴋᴇᴅ"
          - "&8┃ &fNeeds Pickaxe Level: &#FFD000{required}"
        ascension-lore:
          - "&d┃ &fAscension: &d{ascension}&7/&d{max-ascension}"
        ascend-lore:
          - ""
          - "&dᴀꜱᴄᴇɴꜱɪᴏɴ"
          - "&8┃ &fTier: &d{ascension}&7/&d{max-ascension}"
          - "&8┃ &fCost: &#FFD000{ascend-cost}"

    disenchant-menu:
      title: "<dark_gray>Disenchant"
      rows: 6
      filler: {material: BLACK_STAINED_GLASS_PANE, name: " "}
      lore:
        - "<muted>Level: <white>{level}"
        - "<muted>Refund: <white>{refund}"
        - ""
        - "<error>Left <muted>-1 <dark_gray>({refund-1}<dark_gray>)"
        - "<error>Right <muted>-10 <dark_gray>({refund-10}<dark_gray>)"
        - "<error>Shift <muted>remove all <dark_gray>({refund-all}<dark_gray>)"

---

| [← Previous: discord.yml](File-discord-yml.md) | Page 86 of 120 · Default files | [Next: events.yml →](File-events-yml.md) |
|:---|:---:|---:|
