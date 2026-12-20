| [← Previous: ApplePrison wiki](README.md) | Page 2 of 120 · General | [Next: Main config (config.yml) →](Main-config-config-yml.md) |
|:---|:---:|---:|

What you need, how to install ApplePrison and what to set up on the first start.

## Requirements



| Need        | Details                                                                                     |
|-------------|---------------------------------------------------------------------------------------------|
| Server      | Paper 1.21.4 or newer, or Folia (`folia-supported: true`). The plugin loads at `POSTWORLD`. |
| Java        | Java 21.                                                                                    |
| License key | Required. Get it from the AP Development Discord with `/mylicenses`.                        |
| Database    | Nothing to install for SQLite or H2. MySQL, MariaDB or PostgreSQL for networks.             |



## Optional plugins it works with

All of these are soft dependencies in `plugin.yml`. ApplePrison runs without them and hooks in when they are present.



| Plugin             | Used for                                                             |
|--------------------|----------------------------------------------------------------------|
| Vault              | Economy bridge for money                                             |
| PlaceholderAPI     | %appleprison\_...% placeholders and placeholders in ApplePrison text |
| MVdWPlaceholderAPI | MVdW placeholders                                                    |
| floodgate          | Detects Bedrock players for forms                                    |
| Geyser-Spigot      | Bedrock players                                                      |
| LuckPerms          | Permission groups                                                    |
| Multiverse-Core    | World management                                                     |
| WorldGuard         | Import mines from regions, sell prices per region                    |
| helper             | Library hook                                                         |
| PlayerPoints       | Currency provider                                                    |
| CoinsEngine        | Currency provider                                                    |
| ExcellentEconomy   | Currency provider                                                    |
| packetevents       | Packet features (robots, pets, borders, popups)                      |
| ProtocolLib        | Packet features fallback                                             |
| ViaVersion         | Client version checks for dialogs                                    |
| ViaBackwards       | Older clients                                                        |
| ItemsAdder         | Custom items and models                                              |
| Oraxen             | Custom items and models                                              |
| Nexo               | Custom items and models                                              |
| DiscordSRV         | Discord link                                                         |
| LiteBans           | Punishment hook                                                      |
| LibertyBans        | Punishment hook                                                      |
| AdvancedBan        | Punishment hook                                                      |
| BanManager         | Punishment hook                                                      |
| Essentials         | Economy and other hooks                                              |





The "used for" column is a short summary. Only the plugin names are read from `plugin.yml`.



## Install steps

1.  Stop the server.
2.  Put `ApplePrison-1.1.0.jar` in `plugins/`. (The `-unobfuscated` jar from a source build is the same plugin without ProGuard.)
3.  Start the server once. ApplePrison creates `plugins/ApplePrison/` with every config file. It also downloads its database drivers (HikariCP, H2, MariaDB and PostgreSQL) through Paper's library loader.
4.  Open `config.yml` and paste your key into `license-key: ""`.
5.  Pick the storage type (see below), then restart.
6.  Run `/ap lint` in game or in the console to check for mistakes.

## License

The key comes from the AP Development Discord: type `/mylicenses`, copy the key (looks like `AP-ABCD-EFGH-JKLM-NPQR`) and paste it in `config.yml`. Moving to a new host? Use the **Reset servers** button in `/mylicenses`. If the license server can not be reached, the plugin keeps running for a grace period before it disables itself.

## Storage



| type              | Setup                                                                        |
|-------------------|------------------------------------------------------------------------------|
| `SQLITE`          | Default. One file, `data.db`. No setup.                                      |
| `H2`              | One file, `data-h2`. No setup.                                               |
| `MYSQL / MARIADB` | Shared database for networks. Fill host, port, database, username, password. |
| `POSTGRESQL`      | Same as MySQL, PostgreSQL server.                                            |



All types use a HikariCP pool (`storage.pool`). Tables get the prefix `ap_`. Data autosaves every 300 seconds.

## Resource pack

The resource pack gives custom models to enchants, items and menus. Set it under `resource-pack:` in `config.yml`. You can give a `url` and `sha1`, or let ApplePrison host the pack itself with `resource-pack.host` (port 8766 by default). `use-models: auto` uses the models only when the pack is on.

## Bedrock players

- Install Geyser and Floodgate. Bedrock players get native forms instead of chest menus (`bedrock.use-forms: true`).
- Put the Bedrock pack (`.mcpack`) in Geyser's `packs/` folder and the mappings file in Geyser's `custom_mappings/` folder.
- If the Floodgate API is missing, set `bedrock.prefix` to your Floodgate username prefix, such as `.`.

## Private mine world

Private mines live in a void world named `appleprison_pmines`, made by the plugin. On Folia this world must be preloaded at startup. Any void world can use the generator `ApplePrison`.

## Building from source



    ./gradlew build          # builds both jars
    # build/libs/ApplePrison-1.1.0.jar               (ProGuard, for release)
    # build/libs/ApplePrison-1.1.0-unobfuscated.jar  (shadow jar)

---

| [← Previous: ApplePrison wiki](README.md) | Page 2 of 120 · General | [Next: Main config (config.yml) →](Main-config-config-yml.md) |
|:---|:---:|---:|
