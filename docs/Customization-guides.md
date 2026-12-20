| [← Previous: Enchants](Enchant-list.md) | Page 57 of 120 · Guides | [Next: Updates and config migration →](Updates-and-config-migration.md) |
|:---|:---:|---:|

Common changes, step by step.

## Change the colours of the whole plugin

Edit `theme:` in `config.yml` and run `/ap reload`. Every message and menu uses the theme tags.



    theme:
      primary: "#3c9aff"
      secondary: "#5ee6d0"
      brand-from: "#3c9aff"
      brand-to: "#5ee6d0"



## Rename a command



    # commands.yml
    privatemine: {name: island, aliases: [is, plot]}



## Add a currency

1.  Copy the `gems` block in `currencies.yml` and give it a new id, like `shards`.
2.  Add `currency-shards: {name: shards, aliases: [shard]}` to `commands.yml`.
3.  Restart or run `/ap reload`. Now `/shards`, `%appleprison_balance_shards%` and a shards top list work.
4.  Copy a currency finder enchant and set its currency to `shards` to let players earn it.

## Add a mine

1.  Stand where you want it and run `/mine wizard`, or get the wand with `/mine wand` and set two corners.
2.  `/mine create <name>`, then `/mine addblock <name> <material> <weight>`.
3.  `/mine setspawn`, `/mine settimer`, `/mine setpercent` and `/mine setrank` for access.
4.  Or copy `mines/example.yml` to a new file.

## Add a quest



    # quests.yml (or any file in quests/)
    /quests create miner_1 MINE_BLOCKS 5000 DAILY



The `/quests create <id> <type> <amount> [DAILY|WEEKLY|MONTHLY|ONCE]` command writes the quest for you. Edit its rewards in the file after.

## Make a scoreboard for one world



    # scoreboard.yml (shape of a board; see the default file for every key)
    boards:
      mines:
        priority: 10
        worlds: [mines]
        title: ["<brand>ApplePrison"]
        lines:
          - "<muted>Rank <primary>%appleprison_rank%"
          - "<muted>Tokens <accent>%appleprison_balance_tokens_compact%"





Check the key names against the default `scoreboard.yml` ([Default files](File-scoreboard-yml.md)). The example shows the idea, not every option.



## Add an entry to the hub menu

Add an entry to `menu.yml`. Each entry has an icon and actions. Actions use these lines everywhere in the plugin:



| Action                       | Does                   |
|------------------------------|------------------------|
| `[console] <cmd>`            | Runs a console command |
| `[message] <text>`           | Sends a message        |
| `[broadcast] <text>`         | Message to everyone    |
| `[give] <currency> <amount>` | Gives currency         |
| `[item] ...`                 | Gives an item          |
| `[booster] ...`              | Gives a booster        |
| `[actionbar] <text>`         | Action bar             |
| `[title] <text>`             | Title                  |
| `[kick] <text>`              | Kicks the player       |

---

| [← Previous: Enchants](Enchant-list.md) | Page 57 of 120 · Guides | [Next: Updates and config migration →](Updates-and-config-migration.md) |
|:---|:---:|---:|
