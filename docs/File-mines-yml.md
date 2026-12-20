| [← Previous: mineboss.yml](File-mineboss-yml.md) | Page 95 of 120 · Default files | [Next: mining.yml →](File-mining-yml.md) |
|:---|:---:|---:|

# Global mine settings. Every mine has its own file in mines/ (create them in-game with /mine wand + /mine create, or the Area Wizard).
    # Supported shapes: CUBOID, SPHERE, CYLINDER
    # Supported reset modes: INSTANT, GRADUAL, REGROW, WAVE
    reset:
      # Blocks placed per tick across all resetting mines (GRADUAL / WAVE modes). Lower = smoother, higher = faster.
      blocks-per-tick: 50000
      # Seconds before a mined block regrows in REGROW mode.
      regrow-seconds: 15
      # Who sees the reset message: MINE (players in that mine), WORLD, SERVER or NONE
      broadcast: MINE
      # Teleport players standing in a mine to its spawn before it refills.
      teleport-players: true
      # Seconds before reset to warn players inside the mine (when broadcast-reset is enabled).
      warning-seconds: [30, 10, 5]

    hologram:
      # Placeholders: {mine} {percent} {remaining} {volume} {time} {bar}
      lines:
        - "{mine}"
        - "<muted>Mined: <white>{percent}"
        - "{bar}"
        - "<muted>Reset in: <highlight>{time}"
      resetting-text: "&#FF6B6BResetting..."
      scale: 1.3
      shadow: true
      background: "#50000000"
      update-ticks: 20

    warp-menu:
      title: "<dark_gray>Mines"
      rows: 6
      bedrock-content: "Pick a mine to teleport to."
      filler: {material: BLACK_STAINED_GLASS_PANE, name: " "}
      unlocked:
        material: STONE
        use-mine-block: true
        name: "{mine}"
        lore: ["<muted>Mined: <white>{percent}", "<muted>Reset in: <white>{time}", "", "<success>Click to teleport"]
      locked:
        material: BARRIER
        name: "{mine}"
        lore: ["<error>Locked", "<muted>Required rank: <white>{rank}"]

    # Texture of the /mine wand (resource pack model + Geyser custom-model-data).
    wand:
      model: "appleprison:mine_wand"
      custom-model-data: 9319

---

| [← Previous: mineboss.yml](File-mineboss-yml.md) | Page 95 of 120 · Default files | [Next: mining.yml →](File-mining-yml.md) |
|:---|:---:|---:|
