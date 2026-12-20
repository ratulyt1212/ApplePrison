| [← Previous: anticheat.yml](File-anticheat-yml.md) | Page 72 of 120 · Default files | [Next: ascension.yml →](File-ascension-yml.md) |
|:---|:---:|---:|

# ==============================================================================
    # ApplePrison - Animated Armor Sets
    # bonuses: pieces worn -> target -> multiplier (currencies, blocks, xp, procs)
    # effects: applied while wearing all 4 pieces of a set
    # Give with /armor give <player> <set> [piece|all]
    # ==============================================================================

    soulbound: true
    keep-on-death: true
    prevent-container-store: false
    bonus-line: "&8┃ &f{pieces} pcs: &#FFD000{bonus}"

    sets:
      orchard:
        display: "&#3FA34DOrchard"
        effects:
          SPEED: 1
        shop:
          currency: tokens
          piece-cost: 25000
          set-cost: 90000
        upgrade:
          max-level: 5
          currency: tokens
          base-cost: 15000
          cost-multiplier: 1.6
          bonus-per-level: 0.05
        pieces:
          helmet:
            material: LEATHER_HELMET
            model: "appleprison:orchard_helmet"
            custom-model-data: 9401
            equipment-model: "appleprison:orchard"
            color: "3FA34D"
            name: "&#3FA34DOrchard Hood"
            lore:
              - "&#3FA34Dꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 4
              unbreaking: 3
          chestplate:
            material: LEATHER_CHESTPLATE
            model: "appleprison:orchard_chestplate"
            custom-model-data: 9402
            equipment-model: "appleprison:orchard"
            color: "3FA34D"
            name: "&#3FA34DOrchard Vest"
            lore:
              - "&#3FA34Dꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 4
              unbreaking: 3
          leggings:
            material: LEATHER_LEGGINGS
            model: "appleprison:orchard_leggings"
            custom-model-data: 9403
            equipment-model: "appleprison:orchard"
            color: "3FA34D"
            name: "&#3FA34DOrchard Trousers"
            lore:
              - "&#3FA34Dꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 4
              unbreaking: 3
          boots:
            material: LEATHER_BOOTS
            model: "appleprison:orchard_boots"
            custom-model-data: 9404
            equipment-model: "appleprison:orchard"
            color: "3FA34D"
            name: "&#3FA34DOrchard Boots"
            lore:
              - "&#3FA34Dꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 4
              unbreaking: 3
        bonuses:
          2:
            money: 1.15
          4:
            money: 1.35
            tokens: 1.15

      crimson:
        display: "&#C81E28Crimson"
        effects:
          FIRE_RESISTANCE: 1
        shop:
          currency: tokens
          piece-cost: 100000
          set-cost: 360000
        upgrade:
          max-level: 5
          currency: tokens
          base-cost: 50000
          cost-multiplier: 1.65
          bonus-per-level: 0.06
        pieces:
          helmet:
            material: LEATHER_HELMET
            model: "appleprison:crimson_helmet"
            custom-model-data: 9405
            equipment-model: "appleprison:crimson"
            color: "C81E28"
            name: "&#C81E28Crimson Helm"
            lore:
              - "&#C81E28ꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 4
              unbreaking: 3
          chestplate:
            material: LEATHER_CHESTPLATE
            model: "appleprison:crimson_chestplate"
            custom-model-data: 9406
            equipment-model: "appleprison:crimson"
            color: "C81E28"
            name: "&#C81E28Crimson Plate"
            lore:
              - "&#C81E28ꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 4
              unbreaking: 3
          leggings:
            material: LEATHER_LEGGINGS
            model: "appleprison:crimson_leggings"
            custom-model-data: 9407
            equipment-model: "appleprison:crimson"
            color: "C81E28"
            name: "&#C81E28Crimson Greaves"
            lore:
              - "&#C81E28ꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 4
              unbreaking: 3
          boots:
            material: LEATHER_BOOTS
            model: "appleprison:crimson_boots"
            custom-model-data: 9408
            equipment-model: "appleprison:crimson"
            color: "C81E28"
            name: "&#C81E28Crimson Boots"
            lore:
              - "&#C81E28ꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 4
              unbreaking: 3
        bonuses:
          2:
            tokens: 1.20
          4:
            tokens: 1.50
            procs: 1.15

      golden:
        display: "&#FFD700Golden Harvest"
        permission: appleprison.armor.golden
        give-on-join: true
        effects:
          HASTE: 1
        shop:
          currency: gems
          piece-cost: 250
          set-cost: 900
        upgrade:
          max-level: 5
          currency: gems
          base-cost: 150
          cost-multiplier: 1.7
          bonus-per-level: 0.07
        pieces:
          helmet:
            material: GOLDEN_HELMET
            model: "appleprison:golden_helmet"
            custom-model-data: 9409
            equipment-model: "appleprison:golden"
            name: "&#FFD700Harvest Crown"
            lore:
              - "&#FFD700ꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 4
              unbreaking: 3
          chestplate:
            material: GOLDEN_CHESTPLATE
            model: "appleprison:golden_chestplate"
            custom-model-data: 9410
            equipment-model: "appleprison:golden"
            name: "&#FFD700Harvest Plate"
            lore:
              - "&#FFD700ꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 4
              unbreaking: 3
          leggings:
            material: GOLDEN_LEGGINGS
            model: "appleprison:golden_leggings"
            custom-model-data: 9411
            equipment-model: "appleprison:golden"
            name: "&#FFD700Harvest Greaves"
            lore:
              - "&#FFD700ꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 4
              unbreaking: 3
          boots:
            material: GOLDEN_BOOTS
            model: "appleprison:golden_boots"
            custom-model-data: 9412
            equipment-model: "appleprison:golden"
            name: "&#FFD700Harvest Boots"
            lore:
              - "&#FFD700ꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 4
              unbreaking: 3
        bonuses:
          2:
            gems: 1.15
            xp: 1.15
          4:
            gems: 1.40
            xp: 1.35
            blocks: 1.15

      frostbyte:
        display: "&#5DDCFFFrostbyte"
        effects:
          HASTE: 2
          SPEED: 1
        shop:
          currency: gems
          piece-cost: 750
          set-cost: 2700
        upgrade:
          max-level: 5
          currency: gems
          base-cost: 400
          cost-multiplier: 1.75
          bonus-per-level: 0.08
        pieces:
          helmet:
            material: DIAMOND_HELMET
            model: "appleprison:frostbyte_helmet"
            custom-model-data: 9413
            equipment-model: "appleprison:frostbyte"
            name: "&#5DDCFFFrostbyte Visor"
            lore:
              - "&#5DDCFFꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 5
              unbreaking: 4
          chestplate:
            material: DIAMOND_CHESTPLATE
            model: "appleprison:frostbyte_chestplate"
            custom-model-data: 9414
            equipment-model: "appleprison:frostbyte"
            name: "&#5DDCFFFrostbyte Cuirass"
            lore:
              - "&#5DDCFFꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 5
              unbreaking: 4
          leggings:
            material: DIAMOND_LEGGINGS
            model: "appleprison:frostbyte_leggings"
            custom-model-data: 9415
            equipment-model: "appleprison:frostbyte"
            name: "&#5DDCFFFrostbyte Legguards"
            lore:
              - "&#5DDCFFꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 5
              unbreaking: 4
          boots:
            material: DIAMOND_BOOTS
            model: "appleprison:frostbyte_boots"
            custom-model-data: 9416
            equipment-model: "appleprison:frostbyte"
            name: "&#5DDCFFFrostbyte Treads"
            lore:
              - "&#5DDCFFꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 5
              unbreaking: 4
        bonuses:
          2:
            money: 1.30
            xp: 1.25
          4:
            money: 1.65
            tokens: 1.35
            xp: 1.50
            procs: 1.20

      voidwalker:
        display: "&#B366FFVoidwalker"
        effects:
          HASTE: 2
          SPEED: 2
          NIGHT_VISION: 1
        shop:
          currency: gems
          piece-cost: 2000
          set-cost: 7200
        upgrade:
          max-level: 5
          currency: gems
          base-cost: 1000
          cost-multiplier: 1.8
          bonus-per-level: 0.10
        pieces:
          helmet:
            material: NETHERITE_HELMET
            model: "appleprison:voidwalker_helmet"
            custom-model-data: 9417
            equipment-model: "appleprison:voidwalker"
            name: "&#B366FFVoidwalker Crown"
            lore:
              - "&#B366FFꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 5
              unbreaking: 5
          chestplate:
            material: NETHERITE_CHESTPLATE
            model: "appleprison:voidwalker_chestplate"
            custom-model-data: 9418
            equipment-model: "appleprison:voidwalker"
            name: "&#B366FFVoidwalker Shroud"
            lore:
              - "&#B366FFꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 5
              unbreaking: 5
          leggings:
            material: NETHERITE_LEGGINGS
            model: "appleprison:voidwalker_leggings"
            custom-model-data: 9419
            equipment-model: "appleprison:voidwalker"
            name: "&#B366FFVoidwalker Greaves"
            lore:
              - "&#B366FFꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 5
              unbreaking: 5
          boots:
            material: NETHERITE_BOOTS
            model: "appleprison:voidwalker_boots"
            custom-model-data: 9420
            equipment-model: "appleprison:voidwalker"
            name: "&#B366FFVoidwalker Striders"
            lore:
              - "&#B366FFꜱᴇᴛ ʙᴏɴᴜꜱᴇꜱ"
            glow: true
            enchants:
              protection: 5
              unbreaking: 5
        bonuses:
          2:
            money: 1.50
            tokens: 1.50
            gems: 1.35
          4:
            money: 2.00
            tokens: 2.00
            gems: 1.75
            blocks: 1.35
            xp: 1.75
            procs: 1.35

---

| [← Previous: anticheat.yml](File-anticheat-yml.md) | Page 72 of 120 · Default files | [Next: ascension.yml →](File-ascension-yml.md) |
|:---|:---:|---:|
