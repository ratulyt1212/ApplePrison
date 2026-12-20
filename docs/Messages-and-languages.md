| [← Previous: Placeholders](Placeholders.md) | Page 7 of 120 · General | [Next: Menus, dialogs and Bedrock forms →](Menus-dialogs-and-Bedrock-forms.md) |
|:---|:---:|---:|

Every message is in messages.yml and the lang/ folder.

- `messages.yml` holds the default English messages and the prefix (`prefix:`). In 1.1.0 every message that was written in code moved there.
- `lang/` has 25 translations: ar, cs, da, de, es, fr, he, hu, id, it, ja, ko, lt, nl, pl, pt_br, ro, ru, sk, sv, th, tr, uk, vi, zh_cn. Add your own file to add a language.
- The default language is `language:` in `config.yml`. Players pick their own with `/language`.
- `text-replacements.yml` swaps text everywhere it is shown.
- Placeholders in messages use `{name}`. Colours use the theme tags (see [Main config](Main-config-config-yml.md)).

## Sections of messages.yml

`prefix``general``menus``language``anti-dupe``welcome-back``lost-items``admin``currency``multiplier``history``leaderboard``mines``mining``ranks``prestige``rebirth``pickaxe``enchants``autominer``bombs``gangs``events``anticheat``robots``armor``pmines``quests``jobs``shop``pets``battlepass``vouchers``daily``casino``raffle``bosses``sockets``market``vaults``momentum``ui``settings``scoreboard``discord``tournament``orbs``milestones``trade``jackpot``ascension``mine-bosses``mutations``collections``modifiers``blacklight`

## Example



    # ApplePrison messages (English). Translations live in lang/<code>.yml - every key you leave out there falls back
    # to this file. All text is MiniMessage (https://docs.advntr.dev/minimessage/format.html); &-colour codes work too.
    # <prefix> inserts the prefix below. A line starting with [actionbar] or [title] (title|subtitle) is shown there.
    # Set a message to "" to disable it. Placeholders use {curly} braces; PlaceholderAPI %placeholders% also work.
    prefix: "&#FF8A00ᴘʀɪꜱᴏɴ &8» &7"

    general:
      no-permission: "<prefix>&#FF6B6BYou don't have permission to do that."
      player-only: "<prefix>&#FF6B6BOnly players can use this command."
      player-not-found: "<prefix>&#FF6B6BPlayer &f{player} &#FF6B6Bwas not found."
      invalid-number: "<prefix>&#FF6B6B'&f{input}&#FF6B6B' is not a valid amount."
      usage: "<prefix>&7Usage: &#5DDCFF{usage}"
      command-error: "<prefix>&#FF6B6BSomething went wrong. Please contact a staff member."
      inventory-full: "<prefix>&#FF6B6BYour inventory is full."
      data-load-failed: "&#FF6B6BYour prison data could not be loaded. Please reconnect in a moment."
      help-header: "&#FF8A00/{label} &8• &7ᴄᴏᴍᴍᴀɴᴅꜱ"
      help-line: "&8┃ &#5DDCFF{command}"
      value-set: "<prefix>&7Set &f{player} &7to &#FFD000{value}&7."
      reloaded: "<prefix>&#80FF00Reloaded &f{module} &#80FF00configuration."
      not-enough-currency: "<prefix>&#FF6B6BYou don't have enough &f{currency}&#FF6B6B."

    menus:
      prompt: "<prefix>&#FFD000{question} &7(type in chat, or &fcancel&7)"
      prompt-cancelled: "<prefix>&7Cancelled."
      confirm-yes: "&#80FF00CONFIRM"
      confirm-no: "&#FF6B6BCANCEL"
      dialog-close: "&7Close"
      dialog-submit: "&#80FF00Done"
      sign-hint: "^^^^^^^^^^^^^^^"
      input-title: "&#FF8A00ɪɴᴘᴜᴛ"

---

| [← Previous: Placeholders](Placeholders.md) | Page 7 of 120 · General | [Next: Menus, dialogs and Bedrock forms →](Menus-dialogs-and-Bedrock-forms.md) |
|:---|:---:|---:|
