| [← Previous: Default files](Default-files.md) | Page 66 of 120 · Default files | [Next: commands.yml →](File-commands-yml.md) |
|:---|:---:|---:|

# ============================================================
    #  LICENSE KEY (required)
    #  1. Join the AP Development Discord and type /mylicenses
    #  2. Copy your key and paste it between the quotes below
    #     example: license-key: "AP-ABCD-EFGH-JKLM-NPQR"
    #  3. Restart the server
    #  Moving to a new host? Use the Reset servers button in /mylicenses.
    # ============================================================
    license-key: ""

    # ==========================================================================================
    #  ApplePrison - main configuration
    #  Every feature has its own file next to this one. Formulas everywhere accept math like
    #  "1000 * pow(1.05, level)" with + - * / % ^ and pow, min, max, floor, ceil, round, sqrt, log, abs, clamp.
    # ==========================================================================================

    # Default language for chat messages: en, de, es, fr, pt_br (or any file you add in lang/).
    # Players can pick their own language with /language.
    language: en

    # Colour theme. Every message and menu uses these tags, so changing them recolours the whole plugin:
    #   <primary> <secondary> <accent> <highlight> <muted> <success> <error>   and the gradient <brand>
    # Any colour format works in all text: MiniMessage (<#ff4b4b>, <gradient:...>), &a, &#ff4b4b, &x&f&f&4&b&4&b and {#ff4b4b}.
    theme:
      primary: "#ff4b4b"
      secondary: "#ff9a3c"
      accent: "#ffd34d"
      highlight: "#ffe08a"
      muted: "#b3adbd"
      success: "#6ee08a"
      error: "#ff6b6b"
      brand-from: "#ff4b4b"
      brand-to: "#ff9a3c"
      # Progress bars (rankup, pickaxe level, quests, battle pass, backpack, mine holograms)
      bar-complete: "<success>"
      bar-remaining: "<dark_gray>"
      bar-symbol: "|"

    # Short summary a few seconds after joining: unclaimed daily reward, lost items, autominer time, battle pass rewards.
    welcome-back:
      enabled: true
      delay-seconds: 4

    world:
      # Block natural/world mob spawning across prison worlds (custom/plugin spawns still work).
      disable-mob-spawning: true

    storage:
      # SQLITE or H2 (no setup, one file), MYSQL, MARIADB, or POSTGRESQL (shared database for networks)
      type: SQLITE
      sqlite-file: data.db
      h2-file: data-h2
      host: localhost
      port: 3306
      database: appleprison
      username: root
      password: ""
      parameters: "?useSSL=false&characterEncoding=utf8&useUnicode=true"
      table-prefix: ap_
      autosave-seconds: 300
      pool:
        maximum-pool-size: 8
        minimum-idle: 2
        max-lifetime: 1800000
        connection-timeout: 10000

    # Turn whole features on or off. Disabled modules register no commands and use no resources.
    modules:
      currencies: true
      multipliers: true
      history: true
      mines: true
      progression: true
      pickaxes: true
      enchants: true
      mining: true
      anticheat: true
      autominer: true
      bombs: true
      gangs: true
      events: true
      robots: true
      armor: true
      private-mines: true
      quests: true
      jobs: true
      shop: true
      pets: true
      battlepass: true
      daily-rewards: true
      casino: true
      raffle: true
      bosses: true
      sockets: true
      black-market: true
      vaults: true
      momentum: true
      mine-bosses: true
      mine-mutations: true
      collections: true
      daily-modifiers: true
      blacklight: true     # private mines only
      dashboard: true      # the web server itself is off until enabled in dashboard.yml
      settings: true
      leaderboards: true
      vouchers: true
      tournaments: true
      orbs: true
      milestones: true
      trade: true
      ascension: true
      menu: true
      studio: true
      scoreboard: true
      discord: false

    # Worlds where ApplePrison ignores block breaking completely.
    disabled-worlds: []

    bedrock:
      # Show Bedrock (Geyser/Floodgate) players native forms instead of chest menus.
      use-forms: true
      # Floodgate username prefix (e.g. ".") used to spot Bedrock players when the Floodgate API is not available.
      prefix: ""

    menus:
      # Minimum milliseconds between two menu clicks of the same player (stops macro spam).
      click-cooldown-ms: 120
      # Look of every confirmation menu (prestige, rebirth, gang disband, module reload...).
      confirm:
        yes-material: LIME_CONCRETE
        no-material: RED_CONCRETE
        filler-material: GRAY_STAINED_GLASS_PANE
        yes-slot: 11
        no-slot: 15
        yes-model: ""
        no-model: ""
      # Native dialog menus for players on 1.21.6+ clients (server must be Paper 1.21.7+). Everyone else, and Bedrock
      # players, keep the chest GUI / Bedrock forms. The client version comes from ViaVersion when it is installed.
      dialogs:
        enabled: true
        min-protocol: 771
        # Menus with more buttons than this (enchants, backpack, skins...) always stay chest GUIs.
        max-buttons: 24
        columns: 2
        # Info items shown with their texture at the top of a dialog.
        items-in-body: 3
        # Use dialogs for yes/no questions and for typing amounts or names.
        confirm: true
        input: true
        # After a button press the dialog stays as it is (cursor and scroll position kept). true re-sends it with
        # updated texts instead, which scrolls back to the top.
        refresh-after-click: false
      # Typing input for players without dialogs: SIGN (sign editor, needs PacketEvents) or CHAT.
      input-method: SIGN
    # Java resource pack with the pickaxe skins, bombs and pets (ApplePrison-Java.zip from the download).
    # Upload it somewhere (or merge it into your own pack) and paste the direct download url.
    # Bedrock: put ApplePrison-Bedrock.mcpack in Geyser's packs/ folder and appleprison_mappings.json in custom_mappings/.
    resource-pack:
      # Send resourcepack/ApplePrison-Java.zip (upload it somewhere and paste the direct download link).
      enabled: false
      url: ""
      sha1: ""
      required: false
      prompt: "<gray>ApplePrison uses a resource pack for its skins, items and menus."
      # Put ApplePrison's textures (item models) on items: true, false, or auto = only when ApplePrison's resource pack
      # is enabled (this section or built-in host). Without the pack, items fall back to clean vanilla Minecraft textures.
      use-models: auto
      host:
        # Built-in HTTP resource pack server (auto-sends ApplePrison-Java.zip to Java players on join; skips Bedrock).
        enabled: false
        bind-host: "0.0.0.0"
        port: 8766
        # What players download from: http://<your public IP or domain>:<port>/pack.zip (empty = 127.0.0.1, this PC only).
        public-url: ""
        file: "ApplePrison-Java.zip"
        required: false
        prompt: "<gray>Accept the ApplePrison resource pack for custom 3D pickaxes, icons & animations."

    packet-popups:
      enabled: true
      cooldown-ms: 250
      fallback-entity: false

    virtual-breaking:
      enabled: true
      default-on: false
      excluded-enchants: []

    # Update checker. Leave url empty to turn checking off. The url must be https and serve JSON like
    # {"stable": {"version": "1.2.0", "url": "https://...", "security": false}}
    updates:
      enabled: true
      url: ""
      channel: stable
      interval-hours: 6
      # Tell admins (appleprison.admin.update) about a new version when they join.
      notify-on-join: true
      # Show "ApplePrison was updated from X to Y" once after an update.
      notify-after-update: true

    # Anonymous usage statistics (bstats.org). Register the plugin there and put its id here to enable.
    metrics:
      enabled: true
      service-id: 0

    history:
      retention-days: 30
      date-format: "yyyy-MM-dd HH:mm"

    leaderboards:
      size: 10
      refresh-seconds: 300

    placeholders:
      no-gang: ""
      empty-top: "-"

---

| [← Previous: Default files](Default-files.md) | Page 66 of 120 · Default files | [Next: commands.yml →](File-commands-yml.md) |
|:---|:---:|---:|
