| [← Previous: commands.yml](File-commands-yml.md) | Page 68 of 120 · Default files | [Next: icons.yml →](File-icons-yml.md) |
|:---|:---:|---:|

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
      input-continue: "&#80FF00Continue"
      input-cancel: "&#FF6B6BCancel"
      confirm-body: "&#FFD000ᴄᴏɴꜰɪʀᴍ ᴀᴄᴛɪᴏɴ\n&8┃ &fClick confirm below to proceed."
      # Labels of the extra choices Bedrock players get where Java players right/shift-click.
      option-open: "Open"
      option-rename: "Rename"
      option-cycle-icon: "Cycle icon"
      option-buy-one: "Buy 1"
      option-buy-max: "Buy max"
      option-next-tier: "Progress to next tier"
      option-reset: "Reset"
      option-place-editor: "Place in editor area"
      option-place-feet: "Place at your feet"

    language:
      current: "<prefix>&7Your language: &#FFD000{language} &8• &7Available: &f{languages}"
      changed: "<prefix>&#80FF00Language set to &#FFD000{language}&#80FF00."
      unknown: "<prefix>&#FF6B6BUnknown language. Available: &f{languages}"

    anti-dupe:
      note: "&#FF6B6B[Anti-Dupe] &f{player} &#FF6B6Btried to redeem a duplicated note."
      voucher: "&#FF6B6B[Anti-Dupe] &f{player} &#FF6B6Btried to use a duplicated voucher."
      pickaxe: "&#FF6B6B[Anti-Dupe] &f{player} &#FF6B6Bhad a duplicated pickaxe; it was removed."

    welcome-back:
      header: "<prefix>&#FFD000Welcome back, &f{player}&#FFD000! &7Waiting for you:"
      daily: "&8┃ &#FFD000Daily reward &8• &#5DDCFF/daily"
      pass: "&8┃ &#FFD000{amount} battle pass reward(s) &8• &#5DDCFF/pass"
      lost-items: "&8┃ &#FFD000{amount} lost item(s) &8• &#5DDCFF/lostitems"
      autominer: "&8┃ &#FFD000{time} autominer time &8• &#5DDCFF/autominer"

    lost-items:
      title: "&8Lost Items"
      info: "&7Items that did not fit in your inventory. Click one to claim it."
      stored: "<prefix>&#FFD000{amount} &7item(s) did not fit and were saved in &#5DDCFF/lostitems&7."
      reminder: "<prefix>&7You have &#FFD000{amount} &7unclaimed item(s). Use &#5DDCFF/lostitems&7."

    admin:
      info-header: "&#FF8A00PLAYER &8• &f{player} {status}"
      info-online: "&#80FF00(Online)"
      info-offline: "&7(Offline)"
      info-progress: "&8┃ &7Rank: &f{rank} &8• &7Prestige: &f{prestige} &8• &7Rebirth: &f{rebirth}"
      info-blocks: "&8┃ &7Blocks: &#FFD000{blocks}"
      info-balance: "&8┃ &7{currency}: &f{amount}"
      info-pickaxe: "&8┃ &7Pickaxe: &#FFD000Level {level} &8({enchants} enchants)"
      info-pickaxe-none: "&8┃ &7Pickaxe: &cNone"
      perms-header: "&#FF8A00PERMISSIONS"
      perms-header-player: "&#FF8A00PERMISSIONS &8• &f{player}"
      perms-line: "&8┃ {status}&#5DDCFF{node}"
      perms-has: "&#80FF00✔ "
      perms-missing: "&#FF6B6B✖ "
      sim-header: "&#FF8A00SIMULATION &8• &f{mode} &7(@{rate}/hr)"
      sim-prestige: "&8┃ &fP{prestige}: &#FFD000{cost} &8({hours}h){warning}"
      sim-jump: " &#FF6B6B[>10x JUMP]"
      sim-ranks: "&8┃ &7Rank ladder size: &f{ranks} &7ranks."
      save-failed: "&#FF6B6BFailed to save {file}: {error}"
      unknown-item: "<prefix>&#FF6B6BUnknown item '{item}'. Items: &f{items}"
      item-given: "<prefix>&7Gave &f{player} &#FFD000{amount}x &f{item}&7."
      lint-ok: "<prefix>&#80FF00No configuration problems found."
      lint-header: "<prefix>&#FF6B6B{amount} configuration problem(s):"
      lint-line: "&8┃ &#FFD000{issue}"
      season-reset: "<prefix>&#80FF00New season &f{season} &#80FF00started. &7{online} online player(s) reset now, others on next join."
      season-usage: "<prefix>&7Usage: &#5DDCFF/ap season reset <kind,kind,...> &8• &7Kinds: &f{kinds}"
      help:
        - "&#FF8A00ᴘʀɪꜱᴏɴ &8• &7ᴀᴅᴍɪɴ"
        - "&8┃ &#5DDCFF/{label} reload [module] &8• &7Reload configs"
        - "&8┃ &#5DDCFF/{label} modules &8• &7Module overview"
        - "&8┃ &#5DDCFF/{label} version &8• &7Plugin and build info"
        - "&8┃ &#5DDCFF/{label} changelog &8• &7What changed in this version"
        - "&8┃ &#5DDCFF/{label} update &8• &7Check for a new release"
        - "&8┃ &#5DDCFF/{label} module <id> <on|off|reload|files> &8• &7Switch modules"
        - "&8┃ &#5DDCFF/{label} config <get|set|reload> <file> [path] [value] &8• &7Edit any setting"
        - "&8┃ &#5DDCFF/{label} save &8• &7Save all player data"
        - "&8┃ &#5DDCFF/{label} lang [language] &8• &7Your language"
        - "&8┃ &#5DDCFF/{label} lint &8• &7Check configs for mistakes"
        - "&8┃ &#5DDCFF/{label} season reset <kinds> &8• &7Start a new season"
      reloaded: "<prefix>&#80FF00Everything reloaded &8(&7{time}ms&8)&7."
      module-reloaded: "<prefix>&#80FF00Module &f{module} &#80FF00reloaded."
      unknown-module: "<prefix>&#FF6B6BUnknown module &f{module}&#FF6B6B."
      saved: "<prefix>&#80FF00Player data is being saved."
      version:
        - "<prefix>&7ApplePrison &#FFD000{version} &8(&7{channel}, built {date}, {commit}&8)"
        - "&8┃ &7Server: &f{server} &8• &7Minecraft: &f{minecraft} &8• &7Java: &f{java}"
        - "&8┃ &7Modules: &f{modules} &8• &7DB: &f{database} &8• &7Vault: &f{vault} &8• &7Floodgate: &f{bedrock} &8• &7API: &f{api}"
        - "&8┃ &7Newest release: &f{latest}"
      changelog-header: "<prefix>&#FF8A00Changelog &8• &7newest entries"
      changelog-line: "&8┃ &7{line}"
      changelog-empty: "<prefix>&7No changelog is bundled with this build."
      update-available: "<prefix>&#FFD000ApplePrison {version} is available &8(&7you run {current}&8)&7. &f{url}"
      update-security: "<prefix>&#FF3B3BSECURITY UPDATE&#FF6B6B: ApplePrison {version} is available &8(&7you run {current}&8)&7. Update soon: &f{url}"
      updated-notice: "<prefix>&#80FF00ApplePrison updated from {from} to {version}. &7See &f/ap changelog&7."
      update-checking: "<prefix>&7Checking for updates..."
      module-usage: "<prefix>&7/{label} module <id> <on|off|reload|files>"
      module-toggled: "<prefix>&7Module &f{module} &7is now {state}&7."
      module-toggle-failed: "<prefix>&#FF6B6BModule &f{module} &#FF6B6Bcould not be switched (unknown, cancelled or it failed to start)."
      module-files: "<prefix>&7Files of &f{module}&7: &f{files}"
      state-on: "&#80FF00on"
      state-off: "&#FF6B6Boff"
      config-usage: "<prefix>&7/{label} config <get|set|reload> <file> [path] [value]"
      config-value: "<prefix>&f{file}&7 → &f{path}&7 = &#FFD000{value}"
      config-set: "<prefix>&#80FF00Set &f{path}&#80FF00 in &f{file}&#80FF00 to &f{value}&#80FF00 and applied it."
      config-set-failed: "<prefix>&#FF6B6BCould not set &f{path}&#FF6B6B in &f{file}&#FF6B6B (cancelled, bad path or save error)."
      config-missing: "<prefix>&#FF6B6BNo file &f{file}&#FF6B6B in the plugin folder."
      config-applied: "<prefix>&#80FF00Reloaded what reads &f{file}&#80FF00."

    currency:
      give-all-confirm: "&#FFD000This gives &#80FF00{amount} {currency} &#FFD000to all known players! Run &#5DDCFF{command}"
      balance: "<prefix>&7{currency}: &#FFD000{amount}"
      balance-other: "<prefix>&f{player}&7's {currency}: &#FFD000{amount}"
      not-enough: "<prefix>&#FF6B6BYou need &#FFD000{amount} &#FF6B6B{currency}."
      pay-self: "<prefix>&#FF6B6BYou can't pay yourself."
      pay-minimum: "<prefix>&#FF6B6BThe minimum payment is &#FFD000{amount}&#FF6B6B."
      pay-enabled: "<prefix>&#80FF00Payments from other players are now enabled."
      pay-disabled: "<prefix>&#FF6B6BPayments from other players are now disabled."
      pay-target-disabled: "<prefix>&#FF6B6B{player} has payments disabled."
      paid: "<prefix>&7You sent &#FFD000{amount} &7to &f{player}&7."
      received: "<prefix>&7You received &#80FF00{amount} &7from &f{player}&7."
      admin-give: "<prefix>&7Gave &#FFD000{amount} &7to &f{player}&7."
      admin-take: "<prefix>&7Took &#FFD000{amount} &7from &f{player}&7."
      admin-set: "<prefix>&7Set &f{player}&7's {currency} to &#FFD000{amount}&7."
      withdrawn: "<prefix>&7Withdrew &#FFD000{count}x &7note(s) of &#FFD000{amount}&7."
      note-redeemed: "<prefix>&#80FF00Redeemed a note worth &#FFD000{amount}&#80FF00."
      note-invalid: "<prefix>&#FF6B6BThis note was already redeemed."
      exchanged: "<prefix>&#80FF00Exchanged &#FFD000{spent} &#80FF00for &#80FF00{received}&#80FF00."
      exchange-disabled: "<prefix>&#FF6B6BCurrency exchange is currently disabled."
      exchange-unknown: "<prefix>&#FF6B6BUnknown exchange pair."
      exchange-min: "<prefix>&#FF6B6BMinimum exchange amount is &#FFD000{min}&#FF6B6B."
      reloaded: "<prefix>&#80FF00Reloaded currencies.yml."

    multiplier:
      received: "<prefix>&#80FF00You got a &#FFD000x{multiplier} &f{target} &7booster for &f{time}&#80FF00!"
      booster-queued: "<prefix>&7Your &#FFD000x{multiplier} &f{target} &7booster is queued and starts in &f{in}&7."
      given: "<prefix>&7Gave &f{player} &7a &#FFD000x{multiplier} &f{target} &7booster &8(&7{time}&8)&7."
      expired: "<prefix>&7Your &#FFD000x{multiplier} &f{target} &7booster expired."
      global-started: "<prefix>&#FF8A00GLOBAL BOOST! &#FFD000x{multiplier} &f{target} &7for &f{time}!"
      cleared: "<prefix>&7Cleared multipliers of &f{player}&7."
      view-header: "<prefix>&7Multipliers of &f{player}&7:"
      view-line: "&8┃ &f{target}: &#FFD000x{multiplier}"
      reloaded: "<prefix>&#80FF00Reloaded multipliers.yml."

    history:
      cleared: "<prefix>&7Cleared &#FFD000{amount} &7history entries of &f{player}&7."
      reloaded: "<prefix>&#80FF00Reloaded history.yml."
      title: "&8History » {player}"
      entry-name: "&f{type} &7{sign}{amount}"
      entry-lore:
        - "&8┃ &fWhen: &#FFD000{date}"
        - "&8┃ &fCurrency: &#5DDCFF{currency}"
        - "&8┃ &fInfo: &7{detail}"

    leaderboard:
      reloaded: "<prefix>&#80FF00Leaderboards configuration reloaded."
      hologram-created: "<prefix>&#80FF00Leaderboard hologram for &f{board} &#80FF00created here."
      hologram-removed: "<prefix>&7Nearest leaderboard hologram removed."
      hologram-none: "<prefix>&#FF6B6BNo leaderboard hologram within 5 blocks."
      hologram-title: "&#FF8A00ᴛᴏᴘ {board}"
      hologram-line: "&7#{position} &f{player} &8• &#FFD000{value}"
      empty: "&7No entries yet &8• &7Leaderboards refresh every few minutes."
      header: "&#FF8A00ᴛᴏᴘ {board}"
      line: "&8┃ &7#{position} &f{player} &8• &#FFD000{value}"
      unknown: "<prefix>&#FF6B6BUnknown leaderboard &f{board}&#FF6B6B. Try: &f{boards}"
      names:
        prestige: "Prestige"
        rebirth: "Rebirths"
        rank: "Rank"
        blocks: "Blocks Mined"
        gang: "Gangs"
        currency-money: "Money"
        currency-tokens: "Tokens"
        currency-gems: "Gems"

    mines:
      region-not-found: "<prefix>&#FF6B6BWorldGuard region &f{region} &#FF6B6Bwas not found in this world."
      price-editor-title: "&8Prices » {mine}"
      not-found: "<prefix>&#FF6B6BThere is no mine called &f{mine}&#FF6B6B."
      no-access: "<prefix>&#FF6B6BYou can't mine in &f{mine} &#FF6B6Byet."
      resetting: "&#FFD000This mine is resetting..."
      reset-broadcast: "<prefix>&f{mine} &7has been reset!"
      reset-warning: "<prefix>&f{mine} &7resets in &#FFD000{time}&7."
      reset-started: "<prefix>&7Resetting &f{mine}&7."
      reset-all: "<prefix>&7Resetting all mines."
      reloaded: "<prefix>&#80FF00Mines configuration reloaded."
      teleported: "<prefix>&7Teleported to &f{mine}&7."
      wand-given: "<prefix>&7Left/right click two corners, then run &#5DDCFF/mine create <name>&7."
      position-set: "<prefix>&7Position &#FFD000{position} &7set to &f{location}&7."
      no-selection: "<prefix>&#FF6B6BSelect two corners with &#5DDCFF/mine wand &#FF6B6Bfirst."
      invalid-name: "<prefix>&#FF6B6B'{mine}' is taken or invalid (use a-z, 0-9, _ -)."
      created: "<prefix>&#80FF00Mine &f{mine} &#80FF00created &8(&7{volume} blocks&8)&7."
      updated: "<prefix>&#80FF00Mine &f{mine} &#80FF00updated."
      deleted: "<prefix>&7Mine &f{mine} &7deleted &8(&7backup kept as .yml.deleted&8)&7."
      invalid-material: "<prefix>&#FF6B6B'{material}' is not a block."
      invalid-effect: "<prefix>&#FF6B6BUnknown effect '{effect}'."
      block-added: "<prefix>&7Added &f{material} &8(&7weight {weight}&8) &7to &f{mine}&7."
      block-removed: "<prefix>&7Removed &f{material} &7from &f{mine}&7."
      list-header: "<prefix>&7Mines &8(&f{count}&8)&7:"
      list-line: "&8┃ &f{mine} &7{display} &8(&#FFD000{percent} mined&8)"
      info:
        - "&#FF8A00ᴍɪɴᴇ {mine} &8• &7{display}"
        - "&8┃ &fWorld: &#5DDCFF{world} &8• &fVolume: &#FFD000{volume} &8• &fRemaining: &#FFD000{remaining} &8(&7{percent} mined&8)"
        - "&8┃ &fReset: &#FFD000{interval}s &7or &#FFD000{reset-percent}% &8• &fMode: &#5DDCFF{mode}"
        - "&8┃ &fAccess: &7perm &#5DDCFF{permission} &8• &7rank &#FFD000{rank}"
        - "&8┃ &fBlocks: &7{palette}"

    mining:
      milestone-ip-limit: "<prefix>&#FF6B6BThis milestone was already claimed by another account on your connection."
      price-set: "<prefix>&7Price of &f{item} &7set to &#FFD000{price}&7."
      worldguard-missing: "<prefix>&#FF6B6BWorldGuard is not installed."
      price-editor-title: "&8Sell Prices"
      region-editor-title: "&8Sell Prices » {region}"
      need-pickaxe: "&#FF6B6BYou need your prison pickaxe to mine here."
      storage-full: "[title]&#FF6B6BFULL!|&7Sell with &#5DDCFF/sellall &7or upgrade &#5DDCFF/backpack"
      sell-summary: "[actionbar]&#80FF00+{amount} &8• &7{items} items sold"
      sold: "<prefix>&7Sold &#FFD000{items} &7items for &#80FF00{amount} &8(&7x{multiplier}&8)&7."
      nothing-to-sell: "<prefix>&#FF6B6BYou have nothing to sell."
      autosell-on: "<prefix>&7Autosell &#80FF00enabled&7."
      autosell-off: "<prefix>&7Autosell &#FF6B6Bdisabled&7."
      autosell-locked: "<prefix>&#FF6B6BYou haven't unlocked autosell yet."
      backpack-title: "&8Backpack"
      backpack-info: "&#FF8A00ʙᴀᴄᴋᴘᴀᴄᴋ &8• &#FFD000{used}/{capacity}"
      backpack-sell: "&#80FF00Sell Everything"
      backpack-upgrade: "&#5DDCFFUpgrade Backpack"
      backpack-upgraded: "<prefix>&#80FF00Backpack upgraded to level &#FFD000{level}&#80FF00."
      backpack-not-enough: "<prefix>&#FF6B6BYou can't afford this upgrade."
      prices-header: "<prefix>&7Sell prices &8(&f{mine}&8)&7:"
      prices-line: "&8┃ &f{material} &8• &#FFD000{price}"

    ranks:
      ranked-up: "<prefix>&#80FF00Ranked up to &f{rank}&#80FF00!"
      max-ranked-up: "<prefix>&#80FF00Ranked up &#FFD000{count}x&7: &f{from} &8→ &#FFD000{rank}"
      broadcast: "<prefix>&f{player} &7ranked up to &#FFD000{rank}&7!"
      max-rank: "<prefix>&#FFD000You are at the highest rank! Try &#5DDCFF/prestige&7."
      not-enough: "<prefix>&#FF6B6B{rank} costs &#FFD000{cost}&#FF6B6B. You still need &#FFD000{needed}&#FF6B6B."
      set: "<prefix>&7Set &f{player}&7's rank to &#FFD000{rank}&7."
      unknown: "<prefix>&#FF6B6BUnknown rank '{rank}'."
      bedrock-content: "Your rank: {rank}"

    prestige:
      prestiged: "<prefix>&#FF8A00PRESTIGE! &7You are now &#FFD000{prestige}&7."
      max-prestiged: "<prefix>&#80FF00Prestiged &#FFD000{count}x&7: &f{from} &8→ &#FFD000{prestige}"
      broadcast: "<prefix>&f{player} &7reached &#FFD000{prestige}&7!"
      need-max-rank: "<prefix>&#FF6B6BReach &f{rank} &#FF6B6Bto prestige."
      not-enough: "<prefix>&#FF6B6BPrestiging costs &#FFD000{cost}&#FF6B6B."
      max: "<prefix>&#FFD000You reached the maximum prestige!"
      rebirth-hint: "<prefix>&7Ready to go further? Use &#5DDCFF/rebirth&7!"
      confirm-title: "&8Prestige?"
      confirm-info: "&8┃ &fCost: &#FFD000{cost} &8→ &#80FF00{prestige}"

    rebirth:
      rebirthed: "<prefix>&#FF8A00REBIRTH! &7You are now &#FFD000{rebirth}&7."
      broadcast: "<prefix>&f{player} &7was reborn as &#FFD000{rebirth}&7!"
      max: "<prefix>&#FFD000You reached the final rebirth!"
      not-enough: "<prefix>&#FF6B6BYou can't afford this rebirth anymore."
      requirements-header: "<prefix>&7To reach &#FFD000{rebirth}&7, you still need:"
      requirement-line: "&8┃ &#FF6B6B{requirement}"
      req-prestige: "Prestige {prestige} &8(&7you: {current}&8)"
      req-rank: "Rank {rank}"
      req-currency: "{amount}"
      info: "<prefix>&7Rebirth: &#FFD000{rebirth} &8• &7Next: &#5DDCFF{next}"
      ready: "<prefix>&#80FF00You can rebirth now with &#5DDCFF/rebirth&#80FF00!"
      confirm-title: "&8Rebirth?"
      confirm-info:
        - "&8┃ &fBecome: &#FFD000{rebirth}"
        - "&8┃ &#FF6B6BYour rank and prestige will be reset!"

    pickaxe:
      received: "<prefix>&7Here is your prison pickaxe. Right-click air or use &#5DDCFF/enchant &7to upgrade it!"
      hold-pickaxe: "<prefix>&#FF6B6BHold your prison pickaxe."
      target-no-pickaxe: "<prefix>&#FF6B6BThat player is not holding a prison pickaxe."
      level-up: "[title]&#FF8A00PICKAXE LEVEL UP|&7Level &#FFD000{level}"
      next-unlock: "&8» &7You will unlock {enchant} &8(&b{currency}&8) &7in &#FFD000{levels} &7levels!"
      unsupported-material: "<prefix>&#FF6B6BThat pickaxe is not supported! Allowed: &f{allowed}"
      cannot-drop: "<prefix>&#FF6B6BYour pickaxe is soulbound."
      cannot-store: "<prefix>&#FF6B6BYou can't store your pickaxe there."
      info: "<prefix>&7Pickaxe Level &#FFD000{level} &8• &7XP: &f{xp}/{needed} &8• &7Blocks: &f{blocks}"
      given: "<prefix>&7Gave a pickaxe to &f{player}&7."
      converted: "<prefix>&#80FF00This pickaxe is now a prison pickaxe."
      skin-applied: "<prefix>&7Skin set to &#FFD000{skin}&7."
      skin-bought: "<prefix>&#80FF00Unlocked the &#FFD000{skin} &#80FF00skin!"
      skin-unlocked: "<prefix>&7Unlocked &#FFD000{skin} &7for &f{player}&7."
      skin-level: "<prefix>&#FF6B6BThis skin requires pickaxe level &#FFD000{level}&#FF6B6B."
      skin-locked: "<prefix>&#FF6B6BThis skin is locked."
      skin-not-enough: "<prefix>&#FF6B6BThis skin costs &#FFD000{cost}&#FF6B6B."
      unknown-skin: "<prefix>&#FF6B6BUnknown skin '{skin}'."
      reloaded: "<prefix>&#80FF00Reloaded pickaxe.yml and skins.yml."

    enchants:
      loadouts-title: "&#5DDCFFEnchant Loadouts"
      loadout-saved: "<prefix>&#80FF00Saved enchant loadout &#FFD000{name}&#80FF00."
      loadout-applied: "<prefix>&#80FF00Applied enchant loadout &#FFD000{name}&#80FF00."
      loadout-deleted: "<prefix>&#FF6B6BDeleted enchant loadout &#FFD000{name}&#FF6B6B."
      loadout-not-found: "<prefix>&#FF6B6BEnchant loadout &#FFD000{name} &#FF6B6Bnot found."
      value-header: "<prefix>&7Invested in this pickaxe:"
      value-line: "&8┃ &#FFD000{amount}"
      value-none: "&8┃ &7Nothing yet."
      bedrock-content: "Pick an enchant to upgrade."
      upgraded: "<prefix>&f{enchant} &7+{levels} &8→ &#FFD000{level} &8(&7{cost}&8)"
      ascended: "<prefix>&#FF8A00{enchant} &7ascended to &#FFD000{ascension}! &8(&#80FF00+{bonus} power&8)"
      disenchanted: "<prefix>&7Removed &f{levels} &7levels of &f{enchant} &7and refunded &#80FF00{refund}&7."
      not-enough: "<prefix>&#FF6B6BYou need &#FFD000{cost}&#FF6B6B."
      maxed: "<prefix>&#FFD000This enchant is already maxed."
      locked: "<prefix>&#FF6B6BRequires pickaxe level &#FFD000{level}&#FF6B6B."
      unknown: "<prefix>&#FF6B6BUnknown enchant '{enchant}'."
      admin-set: "<prefix>&7Set &f{enchant} &7of &f{player} &7to &#FFD000{level}&7."
      list-line: "&8┃ &f{id} &7{enchant} &8• &7max &#FFD000{max} &7{state}"
      test-result: "<prefix>&#80FF00✔ &f{enchant} &7Lv.{level} &8→ &#FFD000{blocks} &7blocks"
      test-passive: "<prefix>&7{enchant} &8• &7passive, works while you hold the pickaxe"
      test-need-mine: "<prefix>&#FF6B6BStand in a mine holding your prison pickaxe to test enchants."
      test-failed: "<prefix>&#FF6B6B✖ {enchant} failed: &7{error}"
      option-buy: "&#80FF00Buy +{amount}"
      option-max: "&#FFD000Buy Max"
      option-custom: "&#5DDCFFCustom Amount"
      option-ascend: "&#FF8A00Ascend"
      option-remove: "&#FF6B6BRemove {amount}"
      option-remove-all: "&#FF6B6BRemove All"
      option-toggle: "&#FFD000Toggle On/Off"
      option-toggle-messages: "&#5DDCFFToggle Messages"
      custom-amount: "Levels to buy"
      toggles-title: "&8Enchant Settings"
      toggle-lore:
        - "&8┃ &fEnchant: {state}"
        - "&8┃ &fMessages: {messages}"
        - ""
        - "&#5DDCFFLeft: &7Toggle enchant &8• &#FFD000Right: &7Toggle messages"

    autominer:
      status: "[actionbar]&#FF8A00ᴀᴜᴛᴏᴍɪɴᴇʀ &8» &f{blocks} blocks &8• &#80FF00{money} &8• &7{time} left"
      no-pickaxe: "&#FF6B6BCarry your prison pickaxe to use the autominer."
      out-of-time: "<prefix>&#FF6B6BYour autominer time ran out."
      bought: "<prefix>&#80FF00Bought &#FFD000{time} &#80FF00of autominer time."
      not-enough: "<prefix>&#FF6B6BYou can't afford that."
      given: "<prefix>&7Gave &f{player} &#FFD000{time} &7of autominer time."
      voucher-redeemed: "<prefix>&#80FF00+{time} autominer time!"
      region-set: "<prefix>&#80FF00Autominer region &f{region} &#80FF00saved."
      region-removed: "<prefix>&7Autominer region &f{region} &7removed."
      toggled: "<prefix>&fAutominer &8» {state}"
      status-chat: "<prefix>&fAutominer: {state} &8• &fTime: &#FFD000{time} &8• &fRegion: {region} &8• &fRate: &#80FF00{blocks} blocks/{interval}s"
      reloaded: "<prefix>&#80FF00Reloaded autominer.yml."
      regions-list: "<prefix>&7Autominer regions: &f{regions}"

    bombs:
      cooldown: "&#FF6B6BWait &#FFD000{time} &#FF6B6Bbefore throwing another bomb."
      exploded: "<prefix>&7Your bomb broke &#FFD000{blocks} &7blocks!"
      not-in-mine: "<prefix>&#FF6B6BBombs only work inside mines you can use."
      given: "<prefix>&7Gave &f{player} &#FFD000{amount}x &f{bomb}&7."
      unknown: "<prefix>&#FF6B6BUnknown bomb '{bomb}'. Types: &f{types}"
      list: "<prefix>&7Bombs: &f{types}"
      reloaded: "<prefix>&#80FF00Reloaded bombs.yml."
      not-buyable: "<prefix>&#FF6B6BThat bomb cannot be bought in the shop."
      cannot-afford: "<prefix>&#FF6B6BYou need &#FFD000{cost} &#FF6B6Bto buy this bomb."
      bought: "<prefix>&#80FF00Bought &f{amount}x {type} &#80FF00for &#FFD000{cost}&#80FF00!"

    gangs:
      chat-format: "&#5DDCFF[Gang] &f{player} &8(&7{role}&8)&7: &f{message}"
      chat-on: "<prefix>&7Gang chat &#80FF00on&7."
      chat-off: "<prefix>&7Gang chat &#FF6B6Boff&7."
      created: "<prefix>&#80FF00You founded the gang &f{gang}&#80FF00!"
      created-broadcast: "<prefix>&f{player} &7founded the gang &#5DDCFF{gang}&7."
      already-in-gang: "<prefix>&#FF6B6BYou are already in a gang."
      not-in-gang: "<prefix>&#FF6B6BYou are not in a gang."
      invalid-name: "<prefix>&#FF6B6BThat name is taken or invalid (3-16 letters, numbers, _)."
      name-taken: "<prefix>&#FF6B6BThat name is already taken."
      not-enough: "<prefix>&#FF6B6BYou need &#FFD000{cost}&#FF6B6B."
      no-rights: "<prefix>&#FF6B6BYour gang role doesn't have permission for that."
      target-in-gang: "<prefix>&#FF6B6B{player} is already in a gang."
      full: "<prefix>&#FF6B6BThe gang is full. Buy more member slots in &#5DDCFF/gang upgrades&#FF6B6B."
      invited: "<prefix>&7Invited &f{player} &7to your gang."
      invite-received: "<prefix>&f{player} &7invited you to &#5DDCFF{gang}&7. Type &#FFD000/gang accept {gang}&7."
      no-invite: "<prefix>&#FF6B6BYou have no valid gang invite."
      joined: "<prefix>&f{player} &7joined &#5DDCFF{gang}&7!"
      left: "<prefix>&f{player} &7left the gang."
      kicked: "<prefix>&f{player} &#FF6B6Bwas kicked from the gang."
      leader-cannot-leave: "<prefix>&#FF6B6BTransfer leadership or disband the gang first."
      not-member: "<prefix>&#FF6B6B{player} is not in your gang."
      promoted: "<prefix>&f{player} &#80FF00is now an officer."
      demoted: "<prefix>&f{player} &7is now a member."
      transferred: "<prefix>&f{player} &#FFD000now leads the gang."
      renamed: "<prefix>&7The gang is now called &#5DDCFF{gang}&7."
      disband-confirm: "&8Disband your gang?"
      disbanded: "<prefix>&#FF6B6BThe gang &f{gang} &#FF6B6Bwas disbanded."
      deposited: "<prefix>&f{player} &7deposited &#80FF00{amount} &7into the gang bank."
      withdrew: "<prefix>&f{player} &7withdrew &#FFD000{amount} &7from the gang bank."
      bank-currency: "<prefix>&#FF6B6BThe gang bank accepts: &f{currencies}"
      bank-not-enough: "<prefix>&#FF6B6BThe gang bank doesn't have enough."
      upgraded: "<prefix>&#80FF00Gang upgrade &f{upgrade} &#80FF00is now level &#FFD000{level}&#80FF00!"
      upgrade-max: "<prefix>&#FFD000That upgrade is already maxed."
      upgrade-not-enough: "<prefix>&#FF6B6BThe gang bank needs &#FFD000{cost}&#FF6B6B."
      unknown: "<prefix>&#FF6B6BNo gang called '{gang}'."
      admin-done: "<prefix>&#80FF00Done."
      top-header: "&#FF8A00ᴛᴏᴘ ɢᴀɴɢꜱ"
      top-line: "&8┃ &7#{position} &#5DDCFF{gang} &8• &#FFD000{value}"
      info:
        - "&#FF8A00{gang}"
        - "&8┃ &fLeader: &f{leader} &8• &fLevel: &#FFD000{level} &8• &fRank: &#FFD000{top}"
        - "&8┃ &fMembers: &#5DDCFF{members}"
        - "&8┃ &fValue: &#FFD000{value}"
      not-found: "<prefix>&#FF6B6BNo gang called '{gang}'."
      leader-leave: "<prefix>&#FF6B6BTransfer leadership or disband the gang first."
      restricted-name: "<prefix>&#FF6B6BThat gang name contains a restricted word."
      role-changed: "<prefix>&f{player}&7's role is now &#5DDCFF{role}&7."
      level-up: "<prefix>&#80FF00Your gang &f{gang} &#80FF00reached &#FFD000Level {level}&#80FF00!"
      tag-changed: "<prefix>&7Gang tag set to &#5DDCFF[{tag}]&7."
      invalid-tag: "<prefix>&#FF6B6BTag must be 2-{max} letters/numbers."
      desc-changed: "<prefix>&#80FF00Gang description updated."
      color-changed: "<prefix>&7Gang theme color updated: {color}"
      icon-changed: "<prefix>&7Gang icon set to &f{icon}&7."
      open-on: "<prefix>&7Gang join mode is now &#80FF00Open&7."
      open-off: "<prefix>&7Gang join mode is now &#FF6B6BInvite-Only&7."
      pvp-on: "<prefix>&7Gang friendly fire is now &#FF6B6BEnabled&7."
      pvp-off: "<prefix>&7Gang friendly fire is now &#80FF00Disabled&7."
      hq-set: "<prefix>&f{player} &#80FF00set the Gang HQ."
      hq-deleted: "<prefix>&f{player} &7removed the Gang HQ."
      hq-not-set: "<prefix>&#FF6B6BYour gang has no HQ set."
      hq-teleported: "<prefix>&#80FF00Teleported to Gang HQ."
      rally: "<prefix>&#FF8A00RALLY! &f{player} &7marked &#5DDCFF{x}, {y}, {z} &8(&7{world}&8)!"
      already-allies: "<prefix>&#FF6B6BYou are already allied with &f{gang}&#FF6B6B."
      max-allies: "<prefix>&#FF6B6BYou reached the max allies limit ({max})."
      ally-sent: "<prefix>&7Sent an alliance request to &#5DDCFF{gang}&7."
      ally-received: "<prefix>&#5DDCFF{gang} &7wants to ally! Use &#FFD000/gang ally accept {gang}&7."
      no-ally-request: "<prefix>&#FF6B6BNo pending alliance request from that gang."
      allied: "<prefix>&#80FF00You are now allied with &f{gang}&#80FF00!"
      unallied: "<prefix>&#FF6B6BAlliance with &f{gang} &#FF6B6Bended."
      max-rivals: "<prefix>&#FF6B6BYou reached the max rivals limit ({max})."
      rival-added: "<prefix>&#FF6B6BMarked &f{gang} &#FF6B6Bas a Rival!"
      rival-removed: "<prefix>&7Removed &f{gang} &7from Rivals."
      bounty-min: "<prefix>&#FF6B6BMinimum gang bounty is &#FFD000{min}&#FF6B6B."
      bounty-placed: "<prefix>&#FF8A00BOUNTY! &f{placer} &7placed &#FFD000{amount} &7on &#FF6B6B{gang}&7!"
      bounty-claimed: "<prefix>&#FF8A00BOUNTY CLAIMED! &f{player} &7claimed &#FFD000{amount} &7from &#FF6B6B{gang}&7!"
      ally-chat-on: "<prefix>&7Ally chat &#80FF00on&7."
      ally-chat-off: "<prefix>&7Ally chat &#FF6B6Boff&7."
      ally-chat-format: "&#FF8A00[Ally] &f{gang} &#5DDCFF{player}&7: &f{message}"
      spy-on: "<prefix>&7Gang chat spy &#80FF00on&7."
      spy-off: "<prefix>&7Gang chat spy &#FF6B6Boff&7."
      spy-format: "&8[Spy: {gang}] &7{player}: &f{message}"
      spy-ally-format: "&8[AllySpy: {gang}] &7{player}: &f{message}"
      disband-confirm-title: "&#FF6B6BDisband Gang?"
      disband-confirm-lore: "&7This action cannot be undone."

    events:
      none: "<prefix>&7No boost events are currently running."
      list-header: "<prefix>&7Active events &8(&f{count}&8)&7:"
      list-line: "&8┃ &#FFD000{event} &8• &f{time} &7left"
      started: "<prefix>&#80FF00Started &f{event}&#80FF00."
      cannot-start: "<prefix>&#FF6B6B{event} does not exist or is already running."
      stopped: "<prefix>&7Stopped &f{event}&7."
      not-active: "<prefix>&#FF6B6B{event} is not running."
      reloaded: "<prefix>&#80FF00Reloaded events.yml."
      contest-header: "<prefix>&#FFD000{event} &7Results:"
      contest-winner: "&8┃ &#FFD000#{rank} &f{player} &8• &#5DDCFF{score} blocks &8(&#80FF00{rewards}&8)"
      contest-participation: "<prefix>&#80FF00Participation reward: &f{rewards}"
      pending-claimed: "<prefix>&#80FF00Delivered pending event rewards from while you were away: &f{rewards}"
      meteor-strike: "&#FF6B6B☄ Meteor Strike! &f+{rewards}"
      resonance-combo: "&#D280FF✦ Resonance {combo}x! &f+{rewards}"
      fever-wave: "<prefix>&#5DDCFF⚡ Fever Wave #{wave}! &7All active miners received &#80FF00{rewards}&7!"
      hud-contest: "&#FFD000{event} &8┃ &fScore: &#80FF00{score} &8(&#5DDCFF#{rank}&8)"
      hud-fever: "&#5DDCFF{event} &8┃ &fWave #{wave}: &#80FF00{progress}/{threshold}"

    anticheat:
      check: "<prefix>&#FF8A00Quick Check! &7Click the &f{target} &7wool to keep earning &8• &#5DDCFF/verify"
      locked: "&#FF6B6BMining pays nothing until you pass the check: &#5DDCFF/verify"
      passed: "<prefix>&#80FF00Verified! Happy mining."
      failed: "<prefix>&#FF6B6BWrong item, try again."
      nothing-to-verify: "<prefix>&7You have no pending check."
      alert: "<prefix>&#FF6B6B[Anti-Macro] &f{player} &#FF6B6Bfailed the presence check {fails} times."
      check-sent: "<prefix>&7Sent the presence check to &f{player}&7."
      status: "<prefix>&f{player} &8• &7Fails: &#FFD000{fails} &8• &7Next check: &#5DDCFF{next}"
      alerts-on: "<prefix>&7AntiCheat alerts &#80FF00enabled&7."
      alerts-off: "<prefix>&7AntiCheat alerts &#FF6B6Bdisabled&7."
      shadow-on: "<prefix>&7Shadow mode &#FFD000enabled &8(&7alerts only&8)&7."
      shadow-off: "<prefix>&7Shadow mode &#80FF00disabled &8(&7mitigations active&8)&7."
      vl-cleared: "<prefix>&7Cleared violations for &f{player}&7."
      reloaded: "<prefix>&#80FF00Reloaded anticheat.yml."
      staff-on: "<prefix>&7Staff mode &#80FF00enabled&7."
      staff-off: "<prefix>&7Staff mode &#FF6B6Bdisabled&7."
      vanish-on: "<prefix>&7Vanish &#80FF00enabled&7."
      vanish-off: "<prefix>&7Vanish &#FF6B6Bdisabled&7."
      frozen: "<prefix>&#FF6B6BYou are frozen by staff! Do not log out."
      unfrozen: "<prefix>&#80FF00You have been unfrozen."
      freeze-set: "<prefix>&7Froze &f{player}&7."
      freeze-unset: "<prefix>&7Unfroze &f{player}&7."
      freeze-quit: "<prefix>&#FF6B6B{player} logged out while frozen!"
      sc-on: "<prefix>&7Staff chat &#80FF00enabled&7."
      sc-off: "<prefix>&7Staff chat &#FF6B6Bdisabled&7."
      report-sent: "<prefix>&#80FF00Report submitted against &f{player}&#80FF00."

    robots:
      auto-collected: "&7Robots &8» &#80FF00+{amount}"
      added: "<prefix>&f{robot} &7joined your robot crew! &#5DDCFF/robots"
      no-slots: "<prefix>&#FF6B6BAll your robot slots are full."
      collected: "<prefix>&7Your robots earned &#80FF00{amount}&7."
      nothing: "<prefix>&7Your robots have nothing ready yet."
      upgraded: "<prefix>&f{robot} &#80FF00upgraded to level &#FFD000{level}&#80FF00."
      not-enough: "<prefix>&#FF6B6BYou can't afford this upgrade."
      given: "<prefix>&7Gave &f{player} &#FFD000{amount}x &f{robot}&7."
      unknown: "<prefix>&#FF6B6BUnknown robot '{tier}'. Tiers: &f{tiers}"
      generator-opened: "<prefix>&7Your generator built a &#FFD000{robot} &7robot!"
      generator-given: "<prefix>&7Gave &f{player} &#FFD000{amount}x &f{generator} &7robot generator."
      unknown-generator: "<prefix>&#FF6B6BUnknown generator '{generator}'. Generators: &f{generators}"
      removed: "<prefix>&7Picked up &f{robot} &7into your inventory."
      types: "<prefix>&7Robot tiers: &f{types}"
      reloaded: "<prefix>&#80FF00Reloaded robots.yml."
      fed: "<prefix>&#80FF00Fed minion with {food}&7! Remaining fuel: &#FFD000{time}&7."
      none-owned: "<prefix>&#FF6B6BYou don't own any minions yet! Buy one in /minions."
      unknown-food: "<prefix>&#FF6B6BUnknown food '{food}'. Foods: &f{foods}"
      food-given: "<prefix>&7Gave &f{player} &#FFD000{amount}x &f{food}&7."

    armor:
      list: "&6Armor sets: &f{sets}"
      received: "<prefix>&#80FF00You received the &#FFD000{set} &#80FF00armor set!"
      soulbound: "<prefix>&#FF6B6BThis armor is soulbound."
      given: "<prefix>&7Gave &f{player} &7the &#FFD000{set} &7armor set."
      unknown: "<prefix>&#FF6B6BUnknown armor set '{set}'. Sets: &f{sets}"
      reloaded: "<prefix>&#80FF00Reloaded armor configuration and menus."
      not-enough: "<prefix>&#FF6B6BYou need &#FFD000{cost} &#FF6B6Bto do that."
      cannot-buy: "<prefix>&#FF6B6BThis armor cannot be purchased."
      bought-piece: "<prefix>&#80FF00Purchased {piece} of {set} &#80FF00for &#FFD000{cost}&8!"
      bought-set: "<prefix>&#80FF00Purchased full {set} &#80FF00set for &#FFD000{cost}&8!"
      no-piece: "<prefix>&#FF6B6BYou must own the {piece} of {set} &#FF6B6Bto upgrade it."
      max-level: "<prefix>&#FFD000That {piece} of {set} &#FFD000is already at max level."
      upgraded: "<prefix>&#80FF00Upgraded {piece} of {set} &#80FF00to &#FFD000Lv.{level} &#80FF00for &#FFD000{cost}&8!"

    pmines:
      list-full: "<prefix>&#FF6B6BThat list is full &8(&7max {max}&8)&#FF6B6B."
      editor:
        wand-given: "<prefix>&#FFD000Map wand given. &7Left-click and right-click two opposite corners of your build."
        corner-set: "<prefix>&#FFD000Corner {corner} &7set at &f{x}, {y}, {z}&7. Selection: &f{size} &7blocks."
        no-selection: "<prefix>&#FF6B6BSelect your build with the map wand first &7(/pm admin wand)."
        bad-name: "<prefix>&#FF6B6BMap names use a-z, 0-9, _ or - (up to 32)."
        exists: "<prefix>&#FF6B6BA map called &f{map} &#FF6B6Balready exists. &7Use /pm admin edit {map}."
        too-big: "<prefix>&#FF6B6BThat build is {width}x{length}. &7Maps can be at most {max} wide (grid-spacing minus 8)."
        saving: "<prefix>&7Saving the build..."
        save-failed: "<prefix>&#FF6B6BSaving failed: &7{error}"
        created: "<prefix>&#80FF00Map &f{map} &#80FF00created &7({x}x{y}x{z})&#80FF00. &7Now set the mine start, max expansion and spawn."
        saved: "<prefix>&#80FF00Saved &f{map} &7v{version} ({x}x{y}x{z}). &7Use Rebuild plots in the panel to update existing mines."
        edit-started: "<prefix>&#5DDCFFEditing &f{map}&#5DDCFF. &7Your items are stored until you exit. Blue box = mine start, orange = max size, white = map."
        edit-stopped: "<prefix>&7Left the map editor. Your items are back."
        not-editing: "<prefix>&#FF6B6BYou are not editing a map. &7Use /pm admin edit <map>."
        no-source: "<prefix>&#FFD000The build of &f{map} &#FFD000is not placed anywhere. &7Use Place the build in the panel (/pm admin edit {map})."
        missing: "<prefix>&#FFD000{map} still needs: &f{missing}&#FFD000."
        ready: "<prefix>&#80FF00{map} is ready! &7Set it as default in the panel or let players pick it with /pm map."
        outside-map: "<prefix>&#FF6B6BThat spot is outside the saved map box."
        point-set: "<prefix>&7{point} corner {corner}: &f{x}, {y}, {z}"
        box-saved: "<prefix>&#80FF00{point} set &7({width} wide, {depth} deep, {length} long)."
        max-cleared: "<prefix>&7Max expansion cleared: the mine stays at its start size."
        spawn-set: "<prefix>&#80FF00{point} set where you stand."
        visitor-cleared: "<prefix>&7Visitor spawn cleared: visitors use the player spawn."
        outlines-on: "<prefix>&7Outlines on."
        outlines-off: "<prefix>&7Outlines off."
        max-not-around-mine: "<prefix>&#FFD000The max expansion box does not surround the mine start. &7The mine only grows inside both."
        spawn-in-mine: "<prefix>&#FFD000The spawn is inside the area the mine can grow into. &7Players could spawn in blocks."
        no-blocks: "<prefix>&#FF6B6B{map} has no saved blocks."
        no-world: "<prefix>&#FF6B6BThe private mine world is not loaded."
        placing: "<prefix>&7Placing &f{map}&7..."
        placed: "<prefix>&#80FF00{map} placed. &7Edit the blocks, then press Save blocks."
        hold-item: "<prefix>&#FF6B6BHold an item in your main hand."
        hold-block: "<prefix>&#FF6B6BHold a solid block in your main hand."
        rebuilt: "<prefix>&#80FF00Rebuilding {amount} plot(s)."
        deleted: "<prefix>&7Map &f{map} &7deleted."
        unknown-map: "<prefix>&#FF6B6BNo ready map called &f{map}&#FF6B6B."
        map-switched: "<prefix>&#80FF00Your mine is moving to {map}&#80FF00! &7Teleporting when it is built."
        default-set: "<prefix>&#80FF00New private mines now use &f{map}&#80FF00."
        player-map-set: "<prefix>&#80FF00{player}'s mine now uses &f{map}&#80FF00."
      created: "<prefix>&#80FF00Your private mine is ready! Teleporting..."
      already-have: "<prefix>&#FF6B6BYou already own a private mine."
      none: "<prefix>&#FF6B6BNo private mine found."
      closed: "<prefix>&#FF6B6BThat private mine is closed."
      teleported: "<prefix>&7Welcome to &#FFD000{mine}&7!"
      not-enough: "<prefix>&#FF6B6BYou need &#FFD000{cost}&#FF6B6B."
      max-size: "<prefix>&#FFD000Your mine is already at maximum size."
      max-tier: "<prefix>&#FFD000Your mine already has the highest block tier."
      size-upgraded: "<prefix>&#80FF00Your mine is now &#FFD000{size}x{size}&#80FF00!"
      tier-upgraded: "<prefix>&#80FF00Your mine now spawns &#FFD000{tier} &#80FF00blocks!"
      tax-set: "<prefix>&7Sell tax set to &#FFD000{tax}%&7."
      opened: "<prefix>&7Your mine is now &#80FF00open &7to everyone."
      closed-now: "<prefix>&7Your mine is now &#FF6B6Bclosed &8(&7whitelist only&8)&7."
      list-updated: "<prefix>&7Updated access for &f{player}&7."
      deleted: "<prefix>&7Deleted the private mine of &f{player}&7."
      world-missing: "<prefix>&#FF6B6BThe private mine world could not be loaded."
      motd: "<prefix>&#FF8A00[MOTD] &f{motd}"
      motd-set: "<prefix>&#80FF00Updated your private mine MOTD."
      name-set: "<prefix>&#80FF00Updated your private mine display name."
      block-set: "<prefix>&7Mine block palette set to &#FFD000{block}&7."
      cooldown: "<prefix>&#FF6B6BWait &f{time} &#FF6B6Bbefore doing that again."
      void-rescue: "&#7CF06BYou fell off the map. Back to the mine!"
      no-tax: "<prefix>&7You have no unclaimed tax or entry fees."
      tax-claimed: "<prefix>&#80FF00Claimed &#FFD000{amount} &#80FF00from your private mine!"
      fee-set: "<prefix>&7Entry fee set to &#FFD000{fee}&7."
      reset-percent-set: "<prefix>&7Auto-reset threshold set to &#FFD000{percent}%&7."
      kicked: "<prefix>&7Kicked &f{player} &7from your private mine."
      reloaded: "<prefix>&#80FF00Reloaded privatemines.yml."

    quests:
      title: "&8Quests"
      completed: "[title]&#80FF00QUEST COMPLETE|&f{quest}"
      level-up: "<prefix>&f{quest} &7level &#FFD000{level}&7/{levels} unlocked!"
      lore-progress:
        - ""
        - "&#FF8A00ᴘʀᴏɢʀᴇꜱꜱ"
        - "&8┃ &fLevel: &#FFD000{level}&7/{levels}"
        - "&8┃ &fProgress: &#5DDCFF{progress}&7/{goal}"
        - "&8┃ {bar}"
        - "&8┃ &fResets: &7{period}"
      lore-done:
        - ""
        - "&#80FF00COMPLETED"
      lore-locked:
        - ""
        - "&#FF6B6BLOCKED"
        - "&8┃ &fRequires: &7{requires}"
      claimed: "<prefix>&#80FF00Claimed rewards for &#FFD000{quest}&#80FF00!"
      claimed-all: "<prefix>&#80FF00Claimed &#FFD000{count} &#80FF00quest reward(s)!"
      reloaded: "<prefix>&#80FF00Reloaded &#FFD000{count} &#80FF00quests."
      admin-reset: "<prefix>&#80FF00Reset quest &#FFD000{quest} &#80FF00for &f{player}&#80FF00."
      admin-completed: "<prefix>&#80FF00Completed quest &#FFD000{quest} &#80FF00for &f{player}&#80FF00."
      admin-progress: "<prefix>&#80FF00Added &#FFD000{amount} &#80FF00progress to &#FFD000{quest} &#80FF00for &f{player}&#80FF00."
      created: "<prefix>&#80FF00Created quest &#FFD000{quest} &7({type}, {amount}, {period})&#80FF00."
      unknown: "<prefix>&#FF6B6BUnknown quest '{quest}'."
      already-exists: "<prefix>&#FF6B6BQuest '{quest}' already exists."

    jobs:
      joined: "<prefix>&#80FF00You joined the &#FFD000{job} &#80FF00job."
      left: "<prefix>&7You left the &f{job} &7job."
      already: "<prefix>&7You already work as &f{job}&7."
      full: "<prefix>&#FF6B6BYou can only have &#FFD000{max} &#FF6B6Bjobs. Leave one first."
      not-joined: "<prefix>&#FF6B6BYou don't have that job."
      unknown: "<prefix>&#FF6B6BUnknown job '{job}'. Jobs: &f{jobs}"
      level-up: "[title]&#80FF00JOB LEVEL UP|&f{job} &8• &#FFD000Level {level}"
      xp-given: "<prefix>&7Gave &f{player} &#FFD000{amount} &f{job} &7XP."
      reloaded: "<prefix>&#80FF00Jobs config reloaded &8(&f{count} jobs&8)."
      admin-reset: "<prefix>&7Reset &f{job} &7job progress for &#FFD000{player}&7."
      option-join: "&#80FF00Join"
      option-leave: "&#FF6B6BLeave"
      leave-title: "&8Leave this job?"
      leave-info: "&7You will stop earning {job} XP and its boost."
      lore-open:
        - ""
        - "&#FF8A00ɪɴꜰᴏ"
        - "&8┃ &fLevel: &#FFD000{level}&7/{max}"
        - "&8┃ &fBoost: &#5DDCFFx{boost} &7{target}"
        - ""
        - "&#80FF00Click to join &8(&7{joined}/{max-jobs} jobs&8)"
      lore-joined:
        - ""
        - "&#80FF00ACTIVE JOB"
        - "&8┃ &fLevel: &#FFD000{level}&7/{max}"
        - "&8┃ &fXP: &#5DDCFF{xp}&7/{need}"
        - "&8┃ {bar}"
        - "&8┃ &fBoost: &#5DDCFFx{boost} &7{target}"
        - ""
        - "&#FF6B6BClick to leave"

    shop:
      lore:
        - ""
        - "&8┃ &fPrice: &#FFD000{price}"
        - ""
        - "&#80FF00Click to buy"
      lore-bulk:
        - ""
        - "&8┃ &fPrice: &#FFD000{price}"
        - "&8┃ &f{bulk}x Price: &#FFD000{bulk-price}"
        - ""
        - "&#5DDCFFLeft: &7Buy 1 &8• &#FFD000Right: &7Buy {bulk}"
      option-buy: "&#80FF00Buy {amount}"
      back: "&#FF6B6BBack"
      bought: "<prefix>&#80FF00Bought &f{amount}x &#80FF00for &#FFD000{price}&#80FF00."
      not-enough: "<prefix>&#FF6B6BYou need &#FFD000{price}&#FF6B6B."
      no-permission: "<prefix>&#FF6B6BYou don't have permission to open this shop category."
      reloaded: "<prefix>&#80FF00Shop configuration reloaded."
      price-updated: "<prefix>&#80FF00Updated &#FFD000{item} &#80FF00price to &#FFD000{price}&#80FF00."
      unknown-category: "<prefix>&#FF6B6BUnknown shop category &#FFD000{category}&#FF6B6B."
      unknown-item: "<prefix>&#FF6B6BUnknown shop item &#FFD000{item}&#FF6B6B."

    pets:
      unlocked: "<prefix>&#80FF00You unlocked the &#FFD000{pet} &#80FF00pet! Equip it in &#5DDCFF/pets&#80FF00."
      equipped: "<prefix>&f{pet} &#80FF00is now following you."
      unequipped: "<prefix>&f{pet} &7went home."
      locked: "<prefix>&#FF6B6BYou don't own this pet yet. Hatch a &#FFD000Pet Mystery Egg &#FF6B6Bto get one."
      given: "<prefix>&7Gave &f{player} &7the &#FFD000{pet} &7pet."
      unknown: "<prefix>&#FF6B6BUnknown pet '{pet}'. Pets: &f{pets}"
      companion-on: "<prefix>&7Floating pet companion &#80FF00enabled&7."
      companion-off: "<prefix>&7Floating pet companion &#FF6B6Bdisabled&7."
      upgraded: "<prefix>&#80FF00Upgraded {pet} &#80FF00to level &#FFD000{level}&#80FF00!"
      prestiged: "<prefix>&#FF8A00PRESTIGE! &f{pet} &7is now prestige &#FFD000{prestige}&7!"
      max-level: "<prefix>&#FFD000{pet} &7is already at max level!"
      cannot-prestige: "<prefix>&#FF6B6BYour pet must reach level &#FFD000{level} &#FF6B6Bto prestige (or it is already at max prestige)."
      not-enough: "<prefix>&#FF6B6BYou need &#FFD000{cost} &#FF6B6B{currency}."
      skin-changed: "<prefix>&7Changed {pet}&7's skin to &#FFD000{skin}&7."
      egg-given: "<prefix>&7Gave &f{player} &#FFD000{amount}x &7Pet Mystery Egg &8(&7{rarity}&8)&7."
      egg-hatched: "<prefix>&#80FF00Hatched {rarity} {pet}&#80FF00!"
      reloaded: "<prefix>&#80FF00Reloaded pets.yml."
      unknown-rarity: "<prefix>&#FF6B6BUnknown rarity '{rarity}'. Rarities: &f{rarities}"
      lore-equipped:
        - ""
        - "&#80FF00EQUIPPED &8(&7Click to unequip&8)"
      lore-owned:
        - ""
        - "&#FFD000Click to equip"
      lore-locked:
        - ""
        - "&#FF6B6BLocked"

    battlepass:
      new-season: "<prefix>&#FF8A00A new pass started: &f{season}&#FF8A00! &8• &#5DDCFF/pass"
      tier-up: "[title]&#FF8A00PASS TIER {tier}|&7Claim your rewards with &#5DDCFF/pass"
      xp-given: "<prefix>&7Gave &f{player} &#FFD000{amount} &7pass XP."
      premium-set: "<prefix>&7Premium pass of &f{player}&7: {value}"
      cannot-claim: "<prefix>&#FF6B6BYou can't claim that reward (not reached, already claimed, or premium only)."
      claimed: "<prefix>&#80FF00Claimed &#FFD000{amount} &#80FF00reward(s)."
      claim-free: "&#80FF00Claim Free Reward"
      claim-premium: "&#FFD000Claim Premium Reward"
      claim-all: "&#80FF00Claim Everything"
      tier-name: "&#FF8A00ᴛɪᴇʀ {tier}"
      tier-lore:
        - "&#FF8A00ʀᴇᴡᴀʀᴅꜱ"
        - "&8┃ &fFree: {free}"
        - "&8┃ &fPremium: {premium}"
        - "&8┃ &fUnlock: &#5DDCFF{xp} XP"
        - ""
        - "&#5DDCFFLeft: &7Free &8• &#FFD000Right: &7Premium"
      info-lore:
        - "&#FF8A00ꜱᴛᴀᴛꜱ"
        - "&8┃ &fTier: &#FFD000{tier}&7/{tiers}"
        - "&8┃ {bar} &f{xp}&7/{need}"
        - "&8┃ &fPremium: {premium}"
        - "&8┃ &fMining XP Today: &#5DDCFF{today}&7/{cap}"
      state-ready: "&#80FF00Ready"
      state-claimed: "&7Claimed"
      state-locked: "&#FF6B6BLocked"
      state-premium-only: "&#FFD000Premium Only"
      "yes": "&#80FF00Yes"
      "no": "&#FF6B6BNo"

    vouchers:
      unknown: "<prefix>&#FF6B6BUnknown voucher '&f{id}&#FF6B6B'. Available: &f{vouchers}"
      given: "<prefix>&7Gave &#FFD000{amount}x &7{voucher} &7to &f{player}&7."
      given-all: "<prefix>&7Gave &#FFD000{amount}x &7{voucher} &7to &#FFD000{count} &7online player(s)."
      list-header: "<prefix>&7Vouchers (&f{count}&7):"
      list-entry: "&8┃ &f{id} &8- {name}"
      reloaded: "<prefix>&#80FF00Reloaded &#FFD000{count} &#80FF00voucher(s)."
      empty: "<prefix>&#FF6B6BNo vouchers are configured."

    daily:
      claimed: "<prefix>&#80FF00Daily reward claimed! Streak: &#FFD000{streak} &7day(s)."
      already: "<prefix>&#FF6B6BCome back tomorrow for your next reward."
      reminder: "<prefix>&7Your daily reward is waiting: &#5DDCFF/daily"
      day-name: "&#FF8A00ᴅᴀʏ {day}"
      streak: "&#FFD000Streak: &f{streak} day(s)"
      state-claimed: "&#80FF00Claimed"
      state-ready: "&#FFD000Click to claim!"
      state-locked: "&7Not yet"

    casino:
      stats-header: "&#FF8A00COINFLIP STATS &8• &f{player} &8┃ &#80FF00W: {wins} &8/ &#FF6B6BL: {losses} &8┃ &#FFD000Streak: {streak} (Best: {best})"
      stats-line-up: "&8┃ &7{currency}: &#80FF00+{amount}"
      stats-line-down: "&8┃ &7{currency}: &#FF6B6B{amount}"
      top-header: "&#FF8A00COINFLIP TOP &8• &#5DDCFF{currency}"
      top-line: "&8#{position} &f{player} &8• &#FFD000{amount}"
      bad-currency: "<prefix>&#FF6B6BYou can bet: &f{currencies}"
      excluded: "<prefix>&#FF6B6BYou excluded yourself from gambling."
      excluded-now: "<prefix>&7You are now excluded from gambling. Staff can lift it."
      unexcluded: "<prefix>&f{player} &#80FF00can gamble again."
      already-open: "<prefix>&#FF6B6BYou already have a coinflip open &8(&#5DDCFF/cf cancel&8)&#FF6B6B."
      bet-limits: "<prefix>&#FF6B6BBets must be between &#FFD000{min} &#FF6B6Band &#FFD000{max}&#FF6B6B."
      flip-created: "<prefix>&7Coinflip for &#FFD000{amount} &7created &8• &7Hash: &f{hash}…"
      flip-broadcast: "<prefix>&f{player} &7started a coinflip for &#FFD000{amount}&7! &#5DDCFF/cf"
      flip-cancelled: "<prefix>&7Your coinflip was cancelled and refunded."
      flip-expired: "<prefix>&7Nobody joined your coinflip; it was refunded."
      no-flip: "<prefix>&#FF6B6BNo coinflip found."
      flip-gone: "<prefix>&#FF6B6BThat coinflip is no longer available."
      own-flip: "<prefix>&#FF6B6BYou can't join your own coinflip."
      flip-won: "<prefix>&#80FF00YOU WON &#FFD000{amount} &7against &f{player}&7!"
      flip-lost: "<prefix>&#FF6B6BYou lost the coinflip against &f{player}&7."
      big-win: "<prefix>&#FF8A00BIG WIN! &f{player} &7won a &#FFD000{amount} &7coinflip!"
      fair-details: "&8[Fair] &7seed {seed} &8• &7hash {hash} &8• &7seeds {a}/{b} &8• &7#{id}"
      fair-toggled: "<prefix>&7Fairness details: {state}"
      seed: "<prefix>&7Your coinflip seed: &#5DDCFF{seed}"
      verify: "<prefix>&7Flip #{id}: hash valid {hash-ok} &8• &7winner &f{winner} &8• &7seeds {seed} / {a} / {b}"
      verify-unknown: "<prefix>&#FF6B6BNo recent flip with that ID."
      cooldown: "<prefix>&#FF6B6BSlow down a little."
      house-usage: "<prefix>&7Usage: &#5DDCFF/casino <currency> <amount> &8• &7Double or nothing"
      house-disabled: "<prefix>&#FF6B6BDouble or nothing is currently disabled."
      reloaded: "<prefix>&#80FF00Casino config reloaded."
      house-won: "<prefix>&#80FF00DOUBLE! &7You won &#FFD000{amount}&#80FF00!"
      house-lost: "<prefix>&#FF6B6BNothing! You lost &#FFD000{amount}&#FF6B6B."
      board-help: "&7/cf create <currency> <amount>"
      flip-lore:
        - "&8┃ &fBet: &#FFD000{amount}"
        - "&8┃ &fHash: &7{hash}…"
        - ""
        - "&#80FF00Click to join"

    raffle:
      started: "<prefix>&#FF8A00RAFFLE! &7A new raffle started &8• &#5DDCFF/raffle &8(&7{time}&8)"
      winner: "<prefix>&#FF8A00WINNER! &f{player} &7won &#FFD000{amount} &8(&7{tickets}/{total} tickets&8)"
      no-tickets: "<prefix>&7The raffle ended with no tickets."
      none: "<prefix>&7No raffle is running right now."
      limit: "<prefix>&#FF6B6BYou reached the ticket limit."
      bought: "<prefix>&#80FF00Bought &#FFD000{amount} &7ticket(s) for &#FFD000{cost}&7."
      current: "&#FF8A00ᴄᴜʀʀᴇɴᴛ ʀᴀꜰꜰʟᴇ"
      current-lore:
        - "&8┃ &fPool: &#FFD000{pot}"
        - "&8┃ &fWinner Gets: &#80FF00{prize}"
        - "&8┃ &fYour Tickets: &#5DDCFF{mine}&7/{total}"
        - "&8┃ &fWin Chance: &#FFD000{chance}"
        - "&8┃ &fEnds In: &f{time}"
      buy: "&#80FF00Buy Tickets"
      buy-lore: ["&8┃ &fPrice: &#FFD000{price}", "", "&#5DDCFFLeft: &71 &8• &#FFD000Right: &710 &8• &#80FF00Shift: &7Max"]
      buy-amount: "&#80FF00Buy {amount}"
      buy-max: "&#FFD000Buy Max Allowed"
      history: "&#5DDCFFLast Winners"
      admin-done: "<prefix>&#80FF00Done."

    bosses:
      spawned: "<prefix>&#FF6B6BBOSS! &f{boss} &7appeared at &#FFD000{location}&7!"
      defeated: "<prefix>&#80FF00{boss} &7was defeated!"
      top-line: "&8┃ &7#{position} &f{player} &8(&#FFD000{percent}&8)"
      none-alive: "<prefix>&7No boss is alive right now."
      alive: "<prefix>&f{boss} &8• &#FF6B6B{health} HP &7at &#FFD000{location}"
      spawned-admin: "<prefix>&#80FF00Spawned &f{boss}&#80FF00."
      cannot-spawn: "<prefix>&#FF6B6BCould not spawn &f{boss} &#FF6B6B(unknown, already alive, or no location)."
      killed-admin: "<prefix>&7Removed &f{boss}&7."
      location-set: "<prefix>&#80FF00Spawn location of &f{boss} &#80FF00set."
      unknown: "<prefix>&#FF6B6BUnknown boss &f{boss}&#FF6B6B."
      teleported: "<prefix>&#80FF00Teleported to &f{boss}&7's arena."
      reloaded: "<prefix>&#80FF00Reloaded bosses.yml."

    sockets:
      applied: "<prefix>&#80FF00{socket} &7was added to your pickaxe."
      removed: "<prefix>&7{socket} &7was removed from your pickaxe."
      no-slot: "<prefix>&#FF6B6BNo free slot. Level up your pickaxe for more."
      duplicate: "<prefix>&#FF6B6BThat attachment is already on your pickaxe."
      given: "<prefix>&7Gave &f{player} &#FFD000{amount}x &f{socket}&7."
      unknown: "<prefix>&#FF6B6BUnknown ID '{id}'. Known: &f{ids}"
      remove-hint: "&#FF6B6BClick to remove"
      apply-hint: "&#80FF00Click to apply"
      empty-crystal: "&#5DDCFFEmpty Crystal Slot"
      empty-attachment: "&#FFD000Empty Attachment Slot"
      reloaded: "<prefix>&#80FF00Reloaded sockets.yml."

    market:
      new-offers: "<prefix>&#FF8A00BLACK MARKET! &7New offers have arrived &8• &#5DDCFF/bm"
      closed: "&#FF6B6BThe black market is closed right now."
      sold-out: "<prefix>&#FF6B6BSold out."
      limit: "<prefix>&#FF6B6BYou reached the purchase limit for this offer."
      unavailable: "<prefix>&#FF6B6BThis offer is no longer available."
      bought: "<prefix>&#80FF00Deal complete for &#FFD000{price}&#80FF00."
      rotated: "<prefix>&#80FF00Black market rotated."
      reloaded: "<prefix>&#80FF00Black market reloaded."
      rotation: "&7New offers in &#FFD000{time}"
      lore: ["", "&8┃ &fPrice: &#FFD000{price}", "&8┃ &fStock: &#5DDCFF{stock}", "&8┃ &fYour Limit: &#5DDCFF{bought}&7/&f{limit}", "", "&#80FF00Left-Click: Buy 1", "&#FFD000Shift-Left-Click: Buy Max"]

    vaults:
      rename-prompt: "&#FFD000Enter new name for Vault #{number}:"
      title: "&8{name} &7(#{number})"
      in-use: "<prefix>&#FF6B6BThat vault is open somewhere else. Try again in a moment."
      no-access: "<prefix>&#FF6B6BYou only have access to &#FFD000{max} &#FF6B6Bvault(s)."
      renamed: "<prefix>&#80FF00Renamed Vault #{number} to &f{name}&#80FF00."
      icon-set: "<prefix>&#80FF00Set Vault #{number} icon to &#5DDCFF{icon}&#80FF00."
      invalid-icon: "<prefix>&#FF6B6BUnknown item material '&f{icon}&#FF6B6B'."
      reloaded: "<prefix>&#80FF00Reloaded vaults.yml."

    momentum:
      up: "&#FF8A00ᴍᴏᴍᴇɴᴛᴜᴍ &8» {level} &8(&#FFD000{value}&8)"
      down: "&7Momentum dropped &8» &f{level}"
      status: "<prefix>&#FF8A00ᴍᴏᴍᴇɴᴛᴜᴍ &8• {level} &8(&#FFD000{value}&7/&f{max}&8) &8• &#80FF00{bonuses}"
      status-none: "<prefix>&#FF8A00ᴍᴏᴍᴇɴᴛᴜᴍ &8• &7No active tier &8(&#FFD000{value}&7/&f{next}&8)"
      hud-on: "<prefix>&7Momentum HUD &#80FF00enabled&7."
      hud-off: "<prefix>&7Momentum HUD &#FF6B6Bdisabled&7."
      set: "<prefix>&7Set &f{player}&7's momentum to &#FFD000{value}&7."
      reset: "<prefix>&7Reset &f{player}&7's momentum."
      reloaded: "<prefix>&#80FF00Reloaded Momentum configs."

    # Texts used inside menus. Every item name/lore that is not part of a module config lives here.
    ui:
      menu-console: "&#FF8A00Usage: /menu (in-game) or /ap for console/staff."
      previous-page: {name: "&#5DDCFF« Previous Page"}
      next-page: {name: "&#5DDCFFNext Page »"}
      back:
        name: "&#FF6B6B« Back"
        lore: ["&7Return to the previous menu"]
      state-on: "&#80FF00On"
      state-off: "&#FF6B6BOff"
      "yes": "&#80FF00Yes"
      "no": "&#FF6B6BNo"
      free: "&#80FF00Free"
      main-menu:
        title: "&8ApplePrison"
        info:
          name: "&#FF8A00ᴘʀɪꜱᴏɴ &7v{version}"
          lore: ["&8┃ &fModules: &#FFD000{modules}&7/{total}", "&8┃ &fDatabase: &#5DDCFF{database}", "&8┃ &fOnline: &#80FF00{online}", "&8┃ &fSeason: &#FFD000{season}"]
        modules:
          name: "&#FF8A00ᴍᴏᴅᴜʟᴇꜱ"
          lore: ["&7Status and reload of every module"]
        help:
          name: "&#5DDCFFᴄᴏᴍᴍᴀɴᴅꜱ & ʜᴇʟᴘ"
          lore: ["&7Every command of every module,", "&7with permissions"]
        season:
          name: "&#FFD000ꜱᴇᴀꜱᴏɴ ʀᴇꜱᴇᴛ"
          lore: ["&7Wipe chosen progress for everyone", "&7for a new season"]
        reload:
          name: "&#80FF00ʀᴇʟᴏᴀᴅ ᴇᴠᴇʀʏᴛʜɪɴɢ"
          lore: ["&7Reloads all configs and modules"]
        reload-confirm: "&8Reload everything?"
        help-title: "&8Help » Modules"
        help-module:
          name: "&#FF8A00{module}"
          lore: ["&8┃ &fCommands: &#FFD000{commands}", "", "&#5DDCFFClick to view"]
        module-title: "&8Help » {module}"
        command: "&#5DDCFF{command}"
        aliases: "&8┃ &fAliases: &7{aliases}"
        sub-line: "&f{command} &8({permission})"
        sub-line-locked: "&8{command} ({permission})"
        season-title: "&8Season Reset"
        season-entry:
          name: "&#FFD000{data}"
          lore: ["&8┃ &fReset: {state}", "", "&#5DDCFFClick to toggle"]
        season-toggle: "&#FFD000Toggle"
        season-run:
          name: "&#FF6B6BStart New Season"
          lore: ["&8┃ &fSelected: &#FFD000{count} data type(s)"]
        season-confirm: "&8Start a new season?"
        season-warning: ["&#FF6B6BThis resets for EVERY player:", "&f{data}", "&#FF6B6BIt cannot be undone."]
      price-editor:
        entry:
          name: "&#FFD000{item}"
          lore: ["&8┃ &fPrice: &#80FF00{price}", "", "&#5DDCFFClick: &7Change &8• &#FF6B6BShift-Right: &7Remove"]
        set: "&#FFD000Change Price"
        remove: "&#FF6B6BRemove"
        question: "New price for {item} (0 removes it)"
        help:
          name: "&#5DDCFFʜᴏᴡ ᴛᴏ ᴇᴅɪᴛ"
          lore: ["&7Click an item in your inventory", "&7to add a price for it."]
      stats:
        title: "&8Stats » {player}"
        head:
          name: "&#FF8A00{player}"
          lore: ["&8┃ &fRank: &#FFD000{rank}", "&8┃ &fPrestige: &#FFD000{prestige}", "&8┃ &fRebirth: &#FFD000{rebirth}", "", "&8┃ &fBlocks Mined: &#5DDCFF{blocks}", "&8┃ &fThis Session: &#5DDCFF{session}", "&8┃ &fLast Minute: &#5DDCFF{bpm}", "&8┃ &fPlaytime: &#80FF00{playtime}"]
        material:
          name: "&#FFD000{block}"
          lore: ["&8┃ &fMined: &f{amount}", "&8┃ &fShare: &#5DDCFF{percent}"]
        mines: "&#FF8A00ꜰᴀᴠᴏᴜʀɪᴛᴇ ᴍɪɴᴇꜱ"
        mine-line: "&8┃ &f{mine}: &#FFD000{amount}"
        none: "&7Nothing mined yet"
      top:
        title: "&8Leaderboards"
        board:
          name: "&#FF8A00{board}"
          lore: ["&#5DDCFFClick to view"]
        board-title: "&8Top » {board}"
        entry:
          name: "&#FFD000#{position} &f{player}"
          lore: ["&8┃ &fValue: &#80FF00{value}"]
      history:
        filter:
          name: "&#5DDCFFFilter: &f{filter}"
          lore: ["&7Click for the next type"]
        all: "All"
        clear:
          name: "&#FF6B6BClear History"
          lore: ["&7Deletes every entry shown here.", "&#FF6B6BThis cannot be undone."]
      modules:
        title: "&8ApplePrison Modules"
        module:
          name: "&#FF8A00{module}"
          lore: ["&8┃ &fStatus: {state}", "", "&#5DDCFFClick to reload", "&8Toggle modules in config.yml"]
        reload-title: "&8Reload {module}?"
        reload-info: ["&7Players keep their data."]
        reload-all: {name: "&#80FF00Reload Everything"}
      autominer:
        time:
          name: "&#FF8A00ᴀᴜᴛᴏᴍɪɴᴇʀ ᴛɪᴍᴇ"
          lore: ["&8┃ &fRemaining: &#FFD000{time}", "&8┃ &fStatus: {state}"]
        toggle: {name: "&#5DDCFFToggle Autominer"}
        buy:
          name: "&#80FF00Buy {time}"
          lore: ["&8┃ &fCost: &#FFD000{cost}"]
        teleport: {name: "&#FFD000Go to Autominer Area"}
      enchants:
        back: {name: "&#5DDCFF« Back to Enchants"}
        mute-all: {name: "&#FF6B6BMute All Messages"}
      mine-wand:
        name: "&#FF8A00ᴍɪɴᴇ ᴡᴀɴᴅ"
        lore: ["&8┃ &fLeft Click: &#5DDCFFPosition 1", "&8┃ &fRight Click: &#5DDCFFPosition 2", "&8┃ &fThen: &#FFD000/mine create <name>"]
      mine-panel:
        title: "&8Mine » {mine}"
        blocks-title: "&8Blocks » {mine}"
        option-plus: "&#80FF00+{amount}"
        option-minus: "&#FF6B6B-{amount}"
        option-remove: "&#FF6B6BRemove"
        timer:
          name: "&#FFD000Reset Timer: &f{time}"
          lore: ["&8┃ &fLeft: &#80FF00+60s &8• &fRight: &#FF6B6B-60s", "&8┃ &fShift: &#5DDCFF±10 minutes"]
        percent:
          name: "&#FFD000Reset At: &f{percent}% mined"
          lore: ["&8┃ &fLeft: &#80FF00+5% &8• &fRight: &#FF6B6B-5%"]
        mode:
          name: "&#FFD000Reset Mode: &f{mode}"
          lore: ["&#5DDCFFClick to toggle"]
        fly:
          name: "&#FFD000Fly in Mine: {state}"
          lore: ["&#5DDCFFClick to toggle"]
        spawn:
          name: "&#5DDCFFSet Spawn Here"
          lore: ["&#5DDCFFClick to set mine spawn"]
        teleport:
          name: "&#80FF00Teleport"
          lore: ["&#80FF00Click to teleport"]
        reset:
          name: "&#FF6B6BReset Now"
          lore: ["&#FF6B6BClick to reset mine"]
        blocks:
          name: "&#FF8A00Edit Blocks"
          lore: ["&7Change the block palette"]
        block:
          name: "&#FFD000{block}"
          lore: ["&8┃ &fWeight: &f{weight}", "&8┃ &fChance: &#5DDCFF{chance}", "", "&8┃ &fLeft/Right: &#FFD000+1/-1", "&8┃ &fShift-Left: &#80FF00+10", "&8┃ &fShift-Right: &#FF6B6BRemove"]
        effects:
          name: "&#5DDCFFEffects"
          lore: ["&8┃ &fActive: &#FFD000{count} effect(s)", "", "&#5DDCFFClick to edit"]
        effects-title: "&8Effects » {mine}"
        effect:
          name: "&#FFD000{effect}"
          lore: ["&8┃ &fLevel: &f{level}", "", "&#80FF00Left +1 &8• &#FF6B6BRight -1"]
        hologram:
          name: "&#FFD000Hologram: {state}"
          lore: ["&#5DDCFFLeft: &7Move here &8• &#FFD000Right: &7On/Off"]
        hologram-here: "&#5DDCFFMove Hologram Here"
        hologram-toggle: "&#FFD000Hologram On/Off"
        prices:
          name: "&#FFD000Sell Prices"
          lore: ["&8┃ &fCustom Prices: &f{count}", "", "&#5DDCFFClick to edit"]
        access:
          name: "&#5DDCFFAccess"
          lore: ["&8┃ &fPermission: &f{permission}", "&8┃ &fRank: &#FFD000{rank}", "&8┃ &fPrestige: &#FFD000{prestige}", "", "&#5DDCFFLeft: &7Rank &8• &#FFD000Right: &7Permission"]
        access-rank: "&#FFD000Set Required Rank"
        access-permission: "&#5DDCFFSet Permission"
        ask-rank: "Required rank ID (or none)"
        ask-permission: "Required permission (or none)"
        tip:
          name: "&#FF8A00ᴛɪᴘ"
          lore: ["&7Click a block in your own", "&7inventory to add it."]
      backpack:
        item:
          name: "&#FFD000{item}"
          lore: ["&8┃ &fAmount: &f{amount}", "&8┃ &fWorth: &#80FF00{worth}"]
        upgrade-lore: ["&8┃ &fLevel: &f{level} &8→ &#FFD000{next}", "&8┃ &fCapacity: &f{capacity} &8→ &#5DDCFF{next-capacity}", "&8┃ &fCost: &#FFD000{cost}"]
      gang:
        bank-line: "&8┃ &f{currency}: &#FFD000{amount}"
        info:
          name: "&#FF8A00{gang}"
          lore: ["&8┃ &fLeader: &f{leader}", "&8┃ &fMembers: &#5DDCFF{members}&7/{max}", "&8┃ &fValue: &#FFD000{value}"]
        members:
          name: "&#5DDCFFMembers"
          lore: ["&7View and manage members"]
        bank:
          name: "&#FFD000Bank"
          empty: ["&7Empty"]
          hint: ["", "&#5DDCFF/gang deposit <currency> <amount>"]
        upgrades:
          name: "&#80FF00Upgrades"
          lore: ["&7Spend the gang bank on upgrades"]
        leave: {name: "&#FF6B6BLeave / Disband"}
        invites:
          name: "&#FFD000Invites"
          lore: ["&8┃ &fPending: &#5DDCFF{count}"]
        invites-title: "&8Gang Invites"
        invite:
          name: "&#FFD000{player}"
          lore: ["&8┃ &fExpires in: &f{time}", "", "&#FF6B6BClick to cancel"]
        rename:
          name: "&#5DDCFFRename Gang"
          lore: ["&7Leader only"]
        rename-question: "New gang name"
        admin-title: "&8All Gangs"
        admin-entry:
          name: "&#FFD000{gang}"
          lore: ["&8┃ &fLeader: &f{leader}", "&8┃ &fMembers: &#5DDCFF{members}", "&8┃ &fValue: &#FFD000{value}", "", "&#5DDCFFLeft: &7Set value &8• &#FF6B6BShift-Right: &7Disband"]
        admin-disband: "&#FF6B6BDisband Gang"
        admin-value: "New gang value"
        members-title: "&8Gang Members"
        upgrades-title: "&8Gang Upgrades"
        member:
          name: "&#FFD000{player}"
          lore: ["&8┃ &fRole: &#5DDCFF{role}", "&8┃ &fOnline: {online}"]
        role-leader: "Leader"
        role-officer: "Officer"
        role-member: "Member"
        promote: "&#80FF00Promote"
        demote: "&#FFD000Demote"
        kick: "&#FF6B6BKick"
        upgrade:
          name: "&#FFD000{upgrade} &7{level}/{max}"
          lore: ["&8┃ &fCost: &#FFD000{cost} &8(&7gang bank&8)", "&8┃ &fBonus: &#80FF00{bonus}"]
        upgrade-maxed:
          name: "&#80FF00{upgrade} &7{level}/{max}"
          lore: ["&#80FF00MAXED", "&8┃ &fBonus: &#80FF00{bonus}"]
      robots:
        robot:
          name: "&#FF8A00{robot} &7Lv. &#FFD000{level}"
          lore: ["&8┃ &fEarns: &#FFD000{rate} &7/ {interval}", "&8┃ &fReady: &#80FF00{ready}", "&8┃ &fUpgrade: &#5DDCFF{cost}", "", "&#80FF00Left: &7Collect &8• &#5DDCFFRight: &7Upgrade"]
          lore-max: ["&8┃ &fEarns: &#FFD000{rate} &7/ {interval}", "&8┃ &fReady: &#80FF00{ready}", "", "&#80FF00MAX LEVEL", "&#80FF00Left: &7Collect"]
        collect: "&#80FF00Collect"
        upgrade: "&#5DDCFFUpgrade"
        collect-all: {name: "&#80FF00Collect All"}
        info:
          name: "&#FF8A00ʏᴏᴜʀ ʀᴏʙᴏᴛꜱ"
          lore: ["&8┃ &fSlots: &#FFD000{used}&7/{slots}", "&8┃ &fOffline Cap: &#5DDCFF{cap}h"]
      pmine:
        create-title: "&8Private Mine"
        title: "&8Your Private Mine"
        list-title: "&8Open Private Mines"
        create:
          name: "&#80FF00Create Private Mine"
          lore: ["&8┃ &fCost: &#FFD000{cost}"]
        teleport: {name: "&#80FF00Teleport"}
        size:
          name: "&#FFD000Upgrade Size"
          lore: ["&8┃ &fCurrent: &f{size}x{size}", "&8┃ &fNext: &#5DDCFF{next}x{next} &7for &#FFD000{cost}"]
        size-maxed:
          name: "&#FFD000Mine Size"
          lore: ["&8┃ &fCurrent: &f{size}x{size}", "", "&#80FF00MAXED"]
        tier:
          name: "&#FFD000Upgrade Blocks"
          lore: ["&8┃ &fCurrent: &f{tier}", "&8┃ &fNext: &#5DDCFF{next} &7for &#FFD000{cost}"]
        tier-maxed:
          name: "&#FFD000Mine Blocks"
          lore: ["&8┃ &fCurrent: &f{tier}", "", "&#80FF00MAXED"]
        open:
          name: "&#80FF00Open to Everyone"
          lore: ["&#5DDCFFClick to toggle"]
        closed:
          name: "&#FF6B6BClosed (Whitelist Only)"
          lore: ["&#5DDCFFClick to toggle"]
        tax:
          name: "&#FFD000Sell Tax: &f{tax}%"
          lore: ["&#80FF00Left: +1% &8• &#FF6B6BRight: -1%"]
        tax-plus: "&#80FF00+1%"
        tax-minus: "&#FF6B6B-1%"
        reset:
          name: "&#FF6B6BReset Mine"
          lore: ["&8┃ &fMined: &#FFD000{percent}"]
        entry:
          name: "&#FFD000{owner}"
          lore: ["&8┃ &fSize: &f{size}", "&8┃ &fBlocks: &#5DDCFF{tier}", "&8┃ &fTax: &#FFD000{tax}%"]

    settings:
      toggled: "<prefix>&7{setting} &7is now {state}&7."
      reset: "<prefix>&#80FF00All settings have been reset to defaults."
      unknown: "<prefix>&#FF6B6BUnknown setting '&f{id}&#FF6B6B'. Available: &f{settings}"
      reloaded: "<prefix>&#80FF00Reloaded settings.yml."

    scoreboard:
      shown: "<prefix>&#80FF00Scoreboard shown."
      hidden: "<prefix>&7Scoreboard hidden. Use &f/scoreboard &7to show it again."

    discord:
      reloaded: "<prefix>&#80FF00Reloaded discord.yml."
      test-sent: "<prefix>&#80FF00Queued Discord test embed for &f{key}&#80FF00."
      leaderboard-sent: "<prefix>&#80FF00Triggered Discord leaderboard update."
      announced: "<prefix>&#80FF00Sent Discord announcement."
      not-configured: "<prefix>&#FF6B6BDiscord webhook URL is not configured in discord.yml."

    tournament:
      gui-title: "&#FFD000Mining Tournaments"
      started: "<prefix>&#FFD000TOURNAMENT STARTED! &fCategory: &#5DDCFF{type} &8• &fDuration: &#80FF00{time} &8(&7/tournament&8)"
      reminder: "<prefix>&#FFD000{type} Tournament &8• &#5DDCFF{time} &fremaining!"
      stopped: "<prefix>&#FF6B6BThe &#FFD000{type} &7tournament was cancelled."
      ended-header: "<prefix>&#FFD000TOURNAMENT ENDED! &8(&f{type}&8)"
      ended-none: "&8┃ &7No players participated."
      ended-top: "&8┃ &#FFD000#{rank} &f{player} &8— &#80FF00{score}"
      reward-claimed: "<prefix>&#80FF00You received your Mining Tournament reward!"
      already-running: "<prefix>&#FF6B6BA tournament is already running."
      none-running: "<prefix>&#FF6B6BNo tournament is currently running."
      invalid-type: "<prefix>&#FF6B6BInvalid tournament type. Use: &fblocks-mined, tokens-earned, boss-damage, highest-combo"
      reloaded: "<prefix>&#80FF00Reloaded tournaments.yml."

    orbs:
      gui-title: "&#5DDCFFMine Powerup Orbs"
      claimed-buff: "<prefix>&#80FF00ᴏʀʙ ᴀᴄᴛɪᴠᴀᴛᴇᴅ &8┃ {orb} &8(&#FFD000{multiplier}x &7for &#5DDCFF{duration}&8)"
      claimed-reset: "<prefix>&#5DDCFFᴏʀʙ ᴀᴄᴛɪᴠᴀᴛᴇᴅ &8┃ {orb} &8— &fMine instantly reset!"
      claimed-currency: "<prefix>&#80FF00ᴏʀʙ ᴀᴄᴛɪᴠᴀᴛᴇᴅ &8┃ {orb} &8— &#FFD000+{amount} {currency}!"
      spawned: "<prefix>&#80FF00Spawned {orb} &ain mine &#FFD000{mine}&#80FF00."
      cleared: "<prefix>&#80FF00Cleared all active Powerup Orbs."
      invalid-type: "<prefix>&#FF6B6BUnknown orb type '&f{type}&#FF6B6B'."
      reloaded: "<prefix>&#80FF00Reloaded orbs.yml."

    milestones:
      bar-complete: "&#80FF00All Community Goals Completed!"
      console-status: "&#FF8A00Global Milestones Cycle #{cycle}: &f{blocks} blocks"
      console-top-header: "&#FF8A00Top Contributors (Cycle #{cycle}):"
      console-top-line: "&8#{position} &f{player} &8- &#80FF00{amount}"
      unknown-goal: "&#FF6B6BUnknown goal: {goal}"
      reached: "<prefix>&#FF8A00COMMUNITY GOAL REACHED! &f{goal} &8(&#80FF00{blocks} blocks&8) &8• &fTop Miner: &#00E5FF{top1}"
      cycle-reset: "<prefix>&#FF8A00All community goals complete! &fCycle &#FFD000#{cycle} &fhas begun!"
      bar-on: "<prefix>&#80FF00Global Milestones BossBar enabled."
      bar-off: "<prefix>&#FF6B6BGlobal Milestones BossBar hidden."
      top-header: "<prefix>&#FF8A00Top Contributors &8(Cycle #{cycle}):"
      top-empty: "&8┃ &7No contributions recorded yet."
      top-entry: "&8┃ &#FFD000#{rank} &f{player} &8— &#80FF00{blocks} blocks"
      admin-added: "<prefix>&#80FF00Added &#FFD000{amount} &fblocks to Global Milestones (Total: &#80FF00{total}&f)."
      admin-triggered: "<prefix>&#80FF00Manually triggered milestone goal &#FFD000{goal}&#80FF00."
      admin-reset: "<prefix>&#80FF00Reset current Global Milestones cycle."

    trade:
      menu-title: "&#00E5FFᴛʀᴀᴅᴇ &8• &f{player}"
      request-title: "&#00E5FFᴛʀᴀᴅᴇ ʀᴇǫᴜᴇꜱᴛ"
      request-body: "&f{player} &7wants to trade with you!"
      request-accept: "&#80FF00Accept"
      request-decline: "&#FF6B6BDecline"
      self: "<prefix>&#FF6B6BYou cannot trade with yourself."
      target-disabled: "<prefix>&#FF6B6B{player} has trade requests disabled."
      busy: "<prefix>&#FF6B6BEither you or that player is already in a trade."
      too-far: "<prefix>&#FF6B6BYou must be within &#FFD000{distance} &7blocks to trade."
      request-sent: "<prefix>&#80FF00Trade request sent to &f{player}&#80FF00."
      request-received: "<prefix>&#00E5FF{player} &fwants to trade with you! Type &#80FF00/trade accept &for &#FF6B6B/trade deny&f."
      no-request: "<prefix>&#FF6B6BYou have no pending trade request."
      offline: "<prefix>&#FF6B6BThat player is no longer online."
      denied-self: "<prefix>&7Trade request declined."
      denied-other: "<prefix>&#FF6B6B{player} declined your trade request."
      cancelled: "<prefix>&#FF6B6BTrade cancelled. All items have been returned."
      completed: "<prefix>&#80FF00Trade completed with &f{player}&#80FF00!"
      blacklisted: "<prefix>&#FF6B6BThat item cannot be traded."
      offer-full: "<prefix>&#FF6B6BYour trade offer is full."
      not-enough-currency: "<prefix>&#FF6B6BYou no longer have enough &f{currency} &#FF6B6Bfor that trade."
      toggle-on: "<prefix>&#80FF00Incoming trade requests enabled."
      toggle-off: "<prefix>&#FF6B6BIncoming trade requests disabled."

    jackpot:
      console-status: "&#FF8A00Jackpot Pot: &#FFD000{amount} {currency} &7({players} players)"
      drawn-admin: "&#80FF00Jackpot drawn!"
      pot-button: "&#FFD000Pot: {amount} {currency}"
      disabled: "<prefix>&#FF6B6BThe Jackpot Arena is currently disabled."
      limits: "<prefix>&#FF6B6BWagers must be between &#FFD000{min} &7and &#FFD000{max}&7."
      round-started: "<prefix>&#FF8A00JACKPOT! &fPot is at &#FFD000{pot} {currency} &8• &fDrawing in &#00E5FF{time} &8(&#5DDCFF/jackpot&8)"
      entered: "<prefix>&#80FF00Added &#FFD000{amount} {currency} &fto the Jackpot! &8(&fPot: &#FFD000{pot} &8• &fChance: &#00E5FF{chance}%&8)"
      winner: "<prefix>&#FF8A00JACKPOT WINNER! &f{player} &fwon &#FFD000{amount} {currency} &8(&#00E5FF{chance}% chance&8)!"

    ascension:
      console-status: "&#B36BFFAscension entries loaded: &f{count}"
      unknown-entry: "&#FF6B6BUnknown perk/artifact: {id}"
      need-rebirth: "<prefix>&#FF6B6BYou need Rebirth &#FFD000{rebirth} &#FF6B6Bto unlock this."
      maxed: "<prefix>&#FFD000{perk} &fis already at max level!"
      upgraded: "<prefix>&#B36BFFASCENSION! &fUpgraded {perk} &fto level &#80FF00{level}&7/&f{max}&#80FF00!"
      admin-given: "<prefix>&#80FF00Granted &f{player} &f{perk} &8(Lv. {level})&#80FF00."
      admin-reset: "<prefix>&#80FF00Reset Ascension perks and artifacts for &f{player}&#80FF00."

    mine-bosses:
      awakened:
        - "[title]&#FFD000{boss}|&7wants to out-mine you in &f{mine}&7!"
        - "<prefix>&#FFD000MINING RACE! &f{boss} &7is mining &f{mine}&7. Mine faster than it: every block counts, &#FFD000glowing gold blocks &7count a lot. &f{time} &7left!"
      spawned-broadcast: "<prefix>&#FFD000BOSS! &f{boss} &7rose over mine &f{mine}&7!"
      escaped: "<prefix>&f{boss} &7sank back into the stone of &f{mine}&7."
      won-race: "<prefix>&#FF6B6B{boss} &7out-mined you in &f{mine} &7and left with the loot. Mine faster next time!"
      toppled: "<prefix>&#80FF00{boss} &7crumbled in &f{mine}&7! Top miners:"
      defeated-broadcast: "<prefix>&#80FF00{boss} &7was mined down in &f{mine}&7!"
      weak-spot: "&#FFD000Weak spot! &f-{damage} &7from {boss}"
      shield-broken: "&#FFD000Shield broken! &f-{damage} &7from {boss}"
      mine-it: "&7Weapons can't hurt {boss}&7. &fMine the blocks below it!"
      top-line: "&8┃ &7#{position} &f{player} &8(&#FF6B6B{damage} &8• &#FFD000{percent}%&8)"
      reward-mined: "[actionbar]&#80FF00Boss down! &7You did &f{damage} &7of the work (&#FFD000{percent}%&7)."
      rare-drop: "<prefix>&#C77DFFRARE DROP! &f{player} &7got {drop} &7from &f{boss}&7!"
      drop-line: "{drop} &8(&#FFD000{chance}% chance&8)"
      spawned-admin: "<prefix>&#80FF00Spawned a boss in &f{mine}&#80FF00."
      cannot-spawn: "<prefix>&#FF6B6BCould not spawn a boss in &f{mine} &#FF6B6B(one is already alive, or no boss type fits)."
      not-in-mine: "<prefix>&#FF6B6BStand in a mine or name one."
      unknown-mine: "<prefix>&#FF6B6BUnknown mine &f{mine}&#FF6B6B."
      unknown-type: "<prefix>&#FF6B6BUnknown boss type &f{type}&#FF6B6B. Known: &f{types}"
      despawned: "<prefix>&7Removed the boss of &f{mine}&7."
      despawned-all: "<prefix>&7Removed &f{amount} &7mine boss(es)."
      none-active: "<prefix>&7No boss is alive in &f{mine}&7."
      progress-set: "<prefix>&7Boss meter of &f{mine} &7is now &#FFD000{amount}&7/&f{threshold}&7."
      reloaded: "<prefix>&#80FF00Reloaded mineboss.yml."

    mutations:
      started:
        - "<prefix>&#B57CFF✦ ᴍᴜᴛᴀᴛɪᴏɴ &8» {type} &7has hit &f{block} &7in &#FFD000{mine} &7for &f{time}&7!"
        - "[title]{type}|&7{block} in &#FFD000{mine}"
      ended: "<prefix>&7The {type} &7mutation in &#FFD000{mine} &7has faded."
      found: "<prefix>&#B57CFF✦ &fMutation find! &7{amount}x {drop} &8({type}&8)"
      no-mine: "<prefix>&#FF6B6BYou are not in a mine. Name one: &f/mutations start <mine>"
      unknown-mine: "<prefix>&#FF6B6BNo mine called &f{mine}&#FF6B6B."
      unknown-type: "<prefix>&#FF6B6BUnknown mutation type &f{type}&#FF6B6B. Types: &f{types}"
      unknown-block: "<prefix>&#FF6B6B&f{block} &#FF6B6Bis not a block."
      already-active: "<prefix>&#FF6B6B&f{mine} &#FF6B6Balready has a mutation."
      not-active: "<prefix>&#FF6B6B&f{mine} &#FF6B6Bhas no mutation."
      no-types: "<prefix>&#FF6B6BNo mutation types are set up in mutations.yml."
      no-blocks: "<prefix>&#FF6B6B&f{mine} &#FF6B6Bhas no blocks that can mutate."
      admin-started: "<prefix>&#80FF00Started {type} &#80FF00on &f{block} &#80FF00in &f{mine}&#80FF00."
      admin-stopped: "<prefix>&7Stopped the mutation in &f{mine}&7."
      admin-stopped-all: "<prefix>&7Stopped &f{count} &7mutation(s)."
      none-active: "<prefix>&7No mine is mutated right now."
      list-header: "<prefix>&#B57CFFActive mutations &8(&f{count}&8)"
      list-line: "&8┃ &#FFD000{mine} &8• {type} &8• &f{block} &8• &7{time} left"
      reloaded: "<prefix>&#80FF00Reloaded Mine Mutations configs."
      drop-entry: "{drop} &8(&f{chance}%&8, max &f{max}&8)"
      effect-sell: "&fSell &#80FF00x{value}"
      effect-currency: "&#80FF00+{value} &f{currency}/block"
      effect-multiplier: "&#80FF00{value}x &f{target}"
      effect-none: "&7none"

    collections:
      # Toasts: "title|subtitle". In actionbar/chat style the | becomes " • ".
      toast-discover: "&#7CF0B5✦ ɴᴇᴡ ᴇɴᴛʀʏ|&f{entry} &7was added to your album"
      toast-tier: "&#FFD000★ {entry} &8• {tier}|&7{amount} collected &8• &f/collections"
      toast-milestone: "&#80FF00✔ ᴍɪʟᴇꜱᴛᴏɴᴇ|&f{milestone}"
      toast-milestone-ready: "&#80FF00✔ ᴍɪʟᴇꜱᴛᴏɴᴇ ʀᴇᴀᴅʏ|&f{milestone} &8• &7claim in &f/collections"
      claimed: "<prefix>&7Claimed &#FFD000{amount} &7collection reward(s)."
      nothing-to-claim: "<prefix>&7Nothing to claim right now."
      unknown-entry: "<prefix>&cUnknown collection entry &f{input}&c. Use a block name or drop:<id>."
      added: "<prefix>&7Added &#FFD000{amount} &f{entry} &7to &f{player}&7's album."
      reset: "<prefix>&7Reset &f{player}&7's whole album."
      reset-entry: "<prefix>&7Reset &f{entry} &7in &f{player}&7's album."
      reloaded: "<prefix>&#80FF00Reloaded Collections configs."

    modifiers:
      announce:
        - "[title]&#FFD000ᴅᴀɪʟʏ ᴍᴏᴅɪꜰɪᴇʀꜱ|{names}"
        - "<prefix>&#FFD000✦ ᴅᴀɪʟʏ ᴍᴏᴅɪꜰɪᴇʀꜱ &8» &7Today's mine modifiers are in! &8(&f/modifiers&8)"
      announce-line: "  &8• {name} &8» {description}"
      join: "<prefix>&7Today's modifiers: {names} &8• &7resets in &#5DDCFF{time} &8(&f/modifiers&8)"
      rerolled: "<prefix>&7Rerolled today's modifiers: {names}"
      set: "<prefix>&7Today's modifiers are now: {names}"
      cleared: "<prefix>&7Cleared today's modifiers until the next reset."
      unknown: "<prefix>&#FF6B6BUnknown modifier &f{id}&#FF6B6B. Use &f/modifiers list&#FF6B6B."
      toggled-on: "<prefix>&#80FF00Enabled &f{name} &7for today."
      toggled-off: "<prefix>&#FF6B6BDisabled &f{name} &7for today."
      reloaded: "<prefix>&#80FF00Reloaded Daily Modifiers &8(&f{count} &7in the pool&8)."
      list-header: "<prefix>&#FFD000Modifier pool &8(&f{count}&8) &8• &7next reset in &#5DDCFF{time}"
      list-line: "  &8• &7{id} &8» {name} &8(&7{type}, weight {weight}&8)"
      list-line-active: "  &#80FF00✔ &f{id} &8» {name} &8(&7{type}, weight {weight}&8) &#80FF00active"

    blacklight:
      started:
        - "[title]&#B44CFFʙʟᴀᴄᴋ-ʟɪɢʜᴛ|&7The ores are glowing..."
        - "<prefix>&#B44CFFʙʟᴀᴄᴋ-ʟɪɢʜᴛ &8» &fNight falls on private mines. Ores glow, prices are &#80FF00x{prices}&f. Ends in &#E0B0FF{time}&f."
      entered: "[actionbar]&#B44CFFʙʟᴀᴄᴋ-ʟɪɢʜᴛ &8• &fOres glow &8• &#80FF00x{prices} prices"
      ended:
        - "[title]&#E0B0FFSunrise|&7The black-light fades"
        - "<prefix>&7The black-light has ended. Next one in &#E0B0FF{days} &7days."
      state-active: "&#B44CFFActive &8• &fends in &#E0B0FF{time}"
      state-tonight: "&#FFD000Tonight"
      state-days: "&fin &#E0B0FF{days} &fdays"
      status: "<prefix>&#B44CFFʙʟᴀᴄᴋ-ʟɪɢʜᴛ &8• {status} &8• &fPrices &#80FF00x{prices} &8• &fEvery &#E0B0FF{every} &fdays &8• &fKills &#FFD000{kills}"
      mob-killed: "[actionbar]&#B44CFF✦ &f{mob} slain &8• &fKills: &#FFD000{kills}"
      mobs-on: "<prefix>&7Black-light mobs in your private mine are &#80FF00on&7."
      mobs-off: "<prefix>&7Black-light mobs in your private mine are &#FF6B6Boff&7."
      already-active: "<prefix>&#FF6B6BA black-light event is already running."
      not-active: "<prefix>&#FF6B6BNo black-light event is running."
      admin-started: "<prefix>&7Black-light forced on for &#E0B0FF{minutes} &7minutes."
      admin-stopped: "<prefix>&7Black-light stopped."
      admin-next: "<prefix>&7Next black-light set to &#E0B0FF{days} &7days from now."
      reloaded: "<prefix>&#80FF00Reloaded Black-Light configs."

---

| [← Previous: commands.yml](File-commands-yml.md) | Page 68 of 120 · Default files | [Next: icons.yml →](File-icons-yml.md) |
|:---|:---:|---:|
