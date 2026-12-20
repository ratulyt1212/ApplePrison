| [← Previous: collections.yml](File-collections-yml.md) | Page 82 of 120 · Default files | [Next: daily.yml →](File-daily-yml.md) |
|:---|:---:|---:|

# Currencies. Add as many as you like; each gets its own command (bal, pay, withdraw, give/take/set, top).
    # format placeholders: {amount} (compact or commas, see number-style), {commas}, {symbol}
    # The currency with "vault: true" (keep its id "money") is the Vault economy.
    # provider: where the balance is stored. Empty = ApplePrison itself. Other plugins:
    #   vault                    any Vault economy (EssentialsX, CMI, ...)
    #   playerpoints             PlayerPoints (whole numbers)
    #   coinsengine:<currency>   a CoinsEngine currency (online players only)
    currencies:
      money:
        display: "<green>Money"
        symbol: "$"
        color: "<green>"
        format: "<green>{symbol}{amount}"
        number-style: compact      # compact (1.5M), commas (1,500,000) or raw
        starting-balance: 0
        vault: true
        payable: true
        min-pay: 1
        withdrawable: true
        max-balance: 0             # 0 = no limit
        command: {name: money, aliases: [bal, balance]}
      tokens:
        display: "<yellow>Tokens"
        symbol: "✪ "
        color: "<yellow>"
        format: "<yellow>{symbol}{amount}"
        number-style: compact
        starting-balance: 0
        payable: true
        min-pay: 1
        withdrawable: true
        command: {name: tokens, aliases: [token, t]}
      gems:
        display: "<aqua>Gems"
        symbol: "♦ "
        color: "<aqua>"
        format: "<aqua>{symbol}{amount}"
        number-style: compact
        starting-balance: 0
        payable: true
        min-pay: 1
        withdrawable: true
        command: {name: gems, aliases: [gem]}

    vault:
      # Register ApplePrison money as the server economy when no other economy plugin is installed.
      provide-economy: true
      # If another economy plugin (EssentialsX, CMI...) is installed, the money currency uses it.
      use-external-economy: true

    # The item created by /<currency> withdraw. {currency} {amount} {issuer} {color}
    # Each currency may have its own note-item (same keys) to get its own texture, see currencies.<id>.note-item.
    note-item:
      material: PAPER
      model: "appleprison:note"
      custom-model-data: 9301
      name: "{color}<bold>{currency} Note"
      lore:
        - "<gray>Value: {amount}"
        - "<gray>Signed by <white>{issuer}"
        - ""
        - "<yellow>Right-click to redeem"
      glow: true

    # Currency exchange (/currencies, /exchange)
    exchange:
      enabled: true
      permission: "appleprison.currency.exchange"
      sounds:
        success: ENTITY_EXPERIENCE_ORB_PICKUP
        error: ENTITY_VILLAGER_NO
      rates:
        money-to-tokens:
          from: money
          to: tokens
          rate: 0.001
          min-amount: 1000
          tax-percent: 0
          icon: SUNFLOWER
        tokens-to-gems:
          from: tokens
          to: gems
          rate: 0.002
          min-amount: 500
          tax-percent: 5
          icon: EMERALD
        gems-to-tokens:
          from: gems
          to: tokens
          rate: 400.0
          min-amount: 1
          tax-percent: 0
          icon: GOLD_INGOT

---

| [← Previous: collections.yml](File-collections-yml.md) | Page 82 of 120 · Default files | [Next: daily.yml →](File-daily-yml.md) |
|:---|:---:|---:|
