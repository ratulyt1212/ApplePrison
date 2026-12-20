| [← Previous: dashboard.yml](File-dashboard-yml.md) | Page 85 of 120 · Default files | [Next: enchants.yml →](File-enchants-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison — Discord Webhook & Live Leaderboard Configuration
    # Enable module in config.yml (modules.discord: true) and paste your webhook URL(s).
    # Every embed title, description, color, emoji, header, field, and footer is editable.
    # ==============================================================================

    enabled: true
    webhook-url: ""

    # Bot appearance
    username: "ApplePrison"
    avatar-url: ""
    player-avatar-url: "https://mc-heads.net/avatar/{player}/64"
    footer-text: "ApplePrison • Prison Network"
    footer-icon-url: ""
    timestamp: true
    send-interval-ticks: 40

    # Optional per-category webhook overrides (leave "" to use the main webhook-url above)
    channels:
      milestones: ""
      gangs: ""
      events: ""
      players: ""
      leaderboards: ""
      staff: ""

    # ==============================================================================
    # Auto-Updating Discord Leaderboards
    # Posts a rich multi-board embed and edits it in-place using `message-id`.
    # Leave `message-id` empty on first run — the plugin saves it automatically!
    # ==============================================================================
    leaderboards:
      enabled: true
      webhook-url: ""
      message-id: ""
      interval-seconds: 300
      top-limit: 10
      title: "🏆 ApplePrison Live Leaderboards"
      description: "Updated automatically every **5 minutes** • Top **{limit}** players per board"
      color: "#2DD4BF"
      footer: "ApplePrison Leaderboards"
      rank-emojis: ["🥇", "🥈", "🥉"]
      line-format: "{medal} **#{pos}** `{name}` — **{value}**"
      empty-line: "*No entries recorded yet*"
      boards:
        - id: blocks
          title: "⛏️ Top Blocks Mined"
          inline: true
        - id: rank
          title: "🎖️ Top Ranks"
          inline: true
        - id: prestige
          title: "⭐ Top Prestiges"
          inline: true
        - id: rebirth
          title: "🔥 Top Rebirths"
          inline: true
        - id: tokens
          title: "🪙 Top Tokens"
          inline: true
        - id: money
          title: "💰 Top Money"
          inline: true

    # ==============================================================================
    # Event Embeds (A-Z)
    # ==============================================================================
    messages:
      server-start:
        enabled: true
        channel: events
        title: "🟢 Server Online"
        description: "**ApplePrison** is now online and ready for mining!"
        color: "#22C55E"
        fields:
          - { name: "Version", value: "`{version}`", inline: true }
          - { name: "Max Players", value: "`{max}`", inline: true }

      server-stop:
        enabled: true
        channel: events
        title: "🔴 Server Offline"
        description: "**ApplePrison** is shutting down cleanly."
        color: "#EF4444"

      player-join:
        enabled: false
        channel: players
        title: "➕ Player Joined"
        description: "**{player}** connected to the server."
        thumbnail: "{avatar}"
        color: "#2DD4BF"
        fields:
          - { name: "Online", value: "`{online}/{max}`", inline: true }

      player-quit:
        enabled: false
        channel: players
        title: "➖ Player Left"
        description: "**{player}** disconnected from the server."
        thumbnail: "{avatar}"
        color: "#64748B"
        fields:
          - { name: "Online", value: "`{online}/{max}`", inline: true }

      rankup:
        enabled: false
        channel: milestones
        title: "🎖️ Rank Up"
        description: "**{player}** ranked up to **{rank}**!"
        thumbnail: "{avatar}"
        color: "#4CAF50"
        fields:
          - { name: "Player", value: "`{player}`", inline: true }
          - { name: "New Rank", value: "{rank}", inline: true }

      prestige:
        enabled: true
        every: 25
        channel: milestones
        title: "⭐ Prestige Milestone"
        description: "**{player}** reached **Prestige {prestige}**!"
        thumbnail: "{avatar}"
        color: "#F59E0B"
        fields:
          - { name: "Player", value: "`{player}`", inline: true }
          - { name: "Prestige", value: "`{prestige}`", inline: true }

      rebirth:
        enabled: true
        every: 1
        channel: milestones
        title: "🔥 Rebirth Achieved"
        description: "**{player}** ascended to **Rebirth {rebirth}**!"
        thumbnail: "{avatar}"
        color: "#A855F7"
        fields:
          - { name: "Player", value: "`{player}`", inline: true }
          - { name: "Rebirth", value: "`{rebirth}`", inline: true }

      pickaxe-levelup:
        enabled: true
        every: 25
        channel: milestones
        title: "⛏️ Pickaxe Milestone"
        description: "**{player}** leveled their pickaxe to **Level {level}**!"
        thumbnail: "{avatar}"
        color: "#38BDF8"
        fields:
          - { name: "Previous", value: "`Lv.{from}`", inline: true }
          - { name: "Current", value: "`Lv.{to}`", inline: true }

      gang-create:
        enabled: true
        channel: gangs
        title: "🛡️ New Gang Founded"
        description: "**{player}** founded the gang **{gang}**!"
        thumbnail: "{avatar}"
        color: "#06B6D4"
        fields:
          - { name: "Founder", value: "`{player}`", inline: true }
          - { name: "Gang", value: "**{gang}**", inline: true }

      gang-disband:
        enabled: true
        channel: gangs
        title: "💥 Gang Disbanded"
        description: "The gang **{gang}** has been disbanded."
        color: "#F43F5E"

      boost-event:
        enabled: true
        channel: events
        title: "⚡ Boost Event Started"
        description: "**{event}** is now active across the server!"
        color: "#FB923C"

      mine-reset:
        enabled: false
        channel: events
        title: "💎 Mine Reset"
        description: "Mine **{mine}** has been freshly refilled."
        color: "#3B82F6"

      season-reset:
        enabled: true
        channel: events
        title: "🌌 New Season Started"
        description: "Season **{season}** has begun!"
        color: "#EC4899"
        fields:
          - { name: "Reset Scope", value: "`{kinds}`", inline: false }

      anticheat-macro:
        enabled: true
        channel: staff
        title: "🚨 Anti-Macro Check"
        description: "**{player}** triggered an anti-macro check."
        thumbnail: "{avatar}"
        color: "#EF4444"
        fields:
          - { name: "Player", value: "`{player}`", inline: true }
          - { name: "Reason", value: "{reason}", inline: true }

      announce:
        enabled: true
        channel: events
        title: "📢 {title}"
        description: "{message}"
        color: "#2DD4BF"

---

| [← Previous: dashboard.yml](File-dashboard-yml.md) | Page 85 of 120 · Default files | [Next: enchants.yml →](File-enchants-yml.md) |
|:---|:---:|---:|
