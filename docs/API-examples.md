| [← Previous: Events](API-events.md) | Page 64 of 120 · Developers | [Next: Default files →](Default-files.md) |
|:---|:---:|---:|

Copy-ready code for the most common add-ons.

## A custom enchant



    public final class GoldRushEnchant extends PrisonEnchant {
        private double amount;

        public GoldRushEnchant() { super("goldrush"); }

        @Override protected void onLoad(ConfigurationSection settings) {
            amount = settings.getDouble("money", 1000);
        }

        @Override public void onBreak(EnchantContext ctx) {
            double got = ctx.give("money", amount * ctx.level() * ctx.power());
            ctx.notify("<accent>Gold rush! <white>+{amount}", "amount", got);
        }
    }

    // onEnable, after ApplePrison is ready
    EnchantAPI enchants = ApplePrisonAPI.get().enchants();
    if (enchants != null) enchants.register(new GoldRushEnchant());



`EnchantContext` also has `breakBlocks(blocks)` (blocks are sold like normal mining but never trigger more enchants) and `harvestMine()`. Use `registerType("my-type", id -> new MyEnchant(id))` to let owners make enchants of your type with `type: my-type` in a yml file.

## A multiplier source



    ApplePrisonAPI.get().multipliers().register("my-vip-bonus",
        (player, target, cause) -> target.equals("tokens") && player.hasPermission("vip") ? 0.25 : 0);



## Change sell prices



    SellAPI sell = ApplePrisonAPI.get().selling();
    if (sell != null) sell.addPriceModifier("weekend", (player, block, price) -> isWeekend() ? price * 2 : price);



## Read and change config, with a migration



    ConfigAPI cfg = ApplePrisonAPI.get().configApi();
    double tax = cfg.getDouble("privatemines.yml", "tax.max", 50);
    cfg.set("privatemines.yml", "tax.max", 40);
    cfg.apply("privatemines.yml");                       // apply live

    cfg.registerMigration("myaddon.yml", 2, yml -> yml.set("new-key", true));



## Messages



    MessageAPI msg = ApplePrisonAPI.get().messageApi();
    msg.addDefault("myaddon.hello", "<primary>Hello {player}!");
    msg.send(player, "myaddon.hello", Map.of("player", player.getName()));



## Store add-on data on the player



    PlayerDataAPI data = ApplePrisonAPI.get().players();
    data.setCounter(uuid, "myaddon:fish", data.counter(uuid, "myaddon:fish") + 1);
    data.setFlag(uuid, "myaddon:tutorial-done", true);
    data.setData(uuid, "myaddon:title", "Angler");



## A custom quest or job type

Fire a `PrisonActivityEvent`. Any quest or job with that type counts it, so owners can write `type: CATCH_FISH` in `quests.yml`.



    PrisonActivityEvent.fire(player, "CATCH_FISH", "salmon", 1);



## Turn a module on or off



    ApplePrisonAPI.get().moduleApi();   // enable, disable, reload modules and list their files

---

| [← Previous: Events](API-events.md) | Page 64 of 120 · Developers | [Next: Default files →](Default-files.md) |
|:---|:---:|---:|
