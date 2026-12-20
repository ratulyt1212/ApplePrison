| [← Previous: Messages and languages](Messages-and-languages.md) | Page 8 of 120 · General | [Next: Currencies →](Currencies.md) |
|:---|:---:|---:|

Each menu has three looks: a native Dialog for new clients, a chest GUI, and a Bedrock form.

- **Dialogs**: native menus for Paper 1.21.7+ servers and 1.21.6+ clients. Files in `dialogs/`. Settings under `menus.dialogs` in `config.yml` (`min-protocol`, `max-buttons`, `columns`, `confirm`, `input`).
- **Chest GUIs**: files in `guis/`. Each has `title`, `rows`, `filler`, `slots` and `buttons` with material, name, lore and slot.
- **Bedrock forms**: used for Geyser players when `bedrock.use-forms` is on.
- **Icons**: shared icons are in `icons.yml`. Items in `items.yml` and `items/`.
- Text input uses signs or chat (`menus.input-method: SIGN` or `CHAT`).
- `menus.click-cooldown-ms` stops macro click spam (120 ms by default).

## Chest GUI files (guis/)

`admin_enchants.yml``anticheat.yml``armor.yml``autominer.yml``backpack.yml``battlepass.yml``black_market.yml``blacklight_admin.yml``blacklight.yml``bombs.yml``boss.yml``casino.yml``collections_admin.yml``collections.yml``currency.yml``daily_reward.yml``enchants.yml``events.yml``gang.yml``history.yml``jobs.yml``leaderboard.yml``lost_items.yml``main_menu.yml``menu.yml``mine_boss_admin.yml``mine_boss.yml``mine_panel.yml``mine.yml``modifiers_admin.yml``modifiers.yml``modules.yml``momentum.yml``multiplier.yml``mutations_admin.yml``mutations.yml``pet.yml``pickaxe_skins.yml``pickaxe.yml``price_editor.yml``private_mine.yml``progression.yml``quest.yml``raffle.yml``robot.yml``settings.yml``shop.yml``socket.yml``stats.yml``vault.yml`

## Dialog files (dialogs/)

`admin_config.yml``admin_enchants.yml``admin_events.yml``admin_lang.yml``admin_player.yml``anticheat.yml``armor.yml``ascension.yml``autominer.yml``backpack.yml``battlepass.yml``black_market.yml``blacklight_admin.yml``blacklight.yml``bombs.yml``boss.yml``casino.yml``collections.yml``currency.yml``daily_reward.yml``enchants.yml``events.yml``gang.yml``history.yml``jackpot.yml``jobs.yml``leaderboard.yml``main_menu.yml``menu.yml``milestones.yml``mine_boss.yml``mine_panel.yml``mine.yml``modifiers_admin.yml``modifiers.yml``modules.yml``momentum.yml``multiplier.yml``mutations_admin.yml``mutations.yml``orbs.yml``pet.yml``pickaxe_skins.yml``pickaxe.yml``private_mine.yml``progression.yml``quest.yml``raffle.yml``robot.yml``settings.yml``shop.yml``socket.yml``stats.yml``studio.yml``tournaments.yml``trade.yml``vault.yml`

## Example: guis/leaderboard.yml



    # ==============================================================================
    # ApplePrison - Leaderboard Chest GUI
    # Styled with clean section headers + ┃ key-value lines & light hex.
    # ==============================================================================

    title: "&#FF8A00ʟᴇᴀᴅᴇʀʙᴏᴀʀᴅ &8• &f{board}"
    rows: 4

    filler:
      enabled: true
      material: BLACK_STAINED_GLASS_PANE
      name: " "

    slots:
      entries: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26]

    entry:
      material: PLAYER_HEAD
      gang-material: WHITE_BANNER
      name: "{rank_color}#{position} &#80FF00{player}"
      lore:
        - "&#FFD000ꜱᴛᴀᴛꜱ"
        - "&8┃ &fBoard: &#5DDCFF{board}"
        - "&8┃ &fValue: &#80FF00{value}"
      empty-enabled: false
      empty-material: BARRIER
      empty-name: "&7#{position} &8- - - - - - - &7(Empty)"
      empty-lore: []

    buttons:
      sort-prestige:
        slot: 27
        material: NETHER_STAR
        name: "&#80FF00ʙᴏᴀʀᴅ &8• &fPrestige"
        lore:
          - "&#5DDCFFɪɴꜰᴏ"
          - "&8┃ &fView top prestige players"
          - ""
          - "&#80FF00➟ Click to switch"
      sort-rebirth:
        slot: 28
        material: TOTEM_OF_UNDYING
        name: "&#80FF00ʙᴏᴀʀᴅ &8• &fRebirth"
        lore:
          - "&#5DDCFFɪɴꜰᴏ"



## Customizing the hub menu

`/menu` (also `/hub` and `/prison`) opens the player hub. Its entries are in `menu.yml`. Players can change their own menu look with `/menu customize`.

---

| [← Previous: Messages and languages](Messages-and-languages.md) | Page 8 of 120 · General | [Next: Currencies →](Currencies.md) |
|:---|:---:|---:|
