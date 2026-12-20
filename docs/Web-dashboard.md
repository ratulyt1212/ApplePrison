| [← Previous: Blacklight nights](Blacklight-nights.md) | Page 43 of 120 · Modules | [Next: Player settings →](Player-settings.md) |
|:---|:---:|---:|

ApplePrison Command Center web dashboard (JDK built-in HTTP server + SSE telemetry). Disabled by default in dashboard.yml; binds to 127.0.0.1 unless configured otherwise.

Module id `dashboard` in `config.yml` · config `dashboard.yml`

- Off until you enable it in `dashboard.yml`. Binds to 127.0.0.1 port 8765 with a token login.

## Configuration: `dashboard.yml`

Keys from the default `dashboard.yml`, with the comment written above each key. See [Default files](File-dashboard-yml.md) for the full file.



| Key             | Default     | What it does                                                                                                                                                    |
|-----------------|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `enabled`       | `false`     | Web dashboard. Keep bind on 127.0.0.1 unless it is behind a reverse proxy with HTTPS. A random token is generated on first start; paste it into the login page. |
| `bind`          | `127.0.0.1` |                                                                                                                                                                 |
| `port`          | `8765`      |                                                                                                                                                                 |
| `token`         | `""`        |                                                                                                                                                                 |
| `allow-actions` | `true`      | Allow the reload and give-currency buttons.                                                                                                                     |

---

| [← Previous: Blacklight nights](Blacklight-nights.md) | Page 43 of 120 · Modules | [Next: Player settings →](Player-settings.md) |
|:---|:---:|---:|
