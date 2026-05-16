Configuration.md

# Configuration

Endarr is configured through a single `config.yaml` file (the name doesn’t matter; it’s the mounted path that counts). The repository provides a fully commented [config.sample.yaml](https://github.com/onaforeignshore/endarr/blob/main/config.sample.yaml) that you can copy and edit.

All time–based settings accept seconds or **human–readable strings** like `2h`, `90m`, `1d 3h`. They are always normalised to seconds internally. Progress values (`stalled_min_progress`) can be given as a fraction (0.0–1.0) or a percentage (>1).

## Sections

- [Arr Clients](#arr-clients)
- [Download Clients](#download-clients)
- [Successful Torrents](#successful-torrents)
- [Problematic Torrents](#problematic-torrents)
- [General Cleanup](#general-cleanup)
- [Upgrade Handling](#upgrade-handling)
- [Protection](#protection)
- [Dangerous Extensions](#dangerous-extensions)
- [Watchdog](#watchdog)
- [UI Preferences](#ui-preferences)

## Arr Clients

```yaml
arrs:
    - id: radarr_1
      type: radarr
      name: "Radarr"
      enabled: true
      url: "http://radarr:7878"
      api_key: "your-radarr-api-key"
```

Identifies an ARR application that will send webhooks to Endarr. You can add multiple ARR clients, each with a unique `id`.

| Key       | Description                                 |
| --------- | ------------------------------------------- |
| `id`      | Unique identifier (used for overrides)      |
| `type`    | radarr, sonarr, lidarr                      |
| `name`    | Friendly name for the WebUI                 |
| `enabled` | true, false                                 |
| `url`     | ARR API URL (http:/., https://..)           |
| `api_key` | API key from the ARR ( Settings ↔ General ) |

## Download Clients

```yaml
download_clients:
    - id: qb_1
      type: qbittorrent
      name: "qBittorrent"
      enabled: true
      host: "qbittorrent.example.com"
      port: 8080
      username: "admin"
      password: "your-password"
      use_ssl: false
      timeout_seconds: 10
      # watchdog_interval: 900                # optional override
```

Each client is configured separately. Endarr supports multiple clients.

| Key                 | Description                                                                 |
| ------------------- | --------------------------------------------------------------------------- |
| `id`                | Unique identifier (used for overrides)                                      |
| `type`              | qbittorrent, transmission, deluge, rtorrent, utorrent, flood                |
| `name`              | Friendly name for the WebUI                                                 |
| `enabled`           | true, false                                                                 |
| `host`              | Hostname, IP, or FQDN of the client                                         |
| `port`              | Port number (defaults vary by client)                                       |
| `username`          | Login username                                                              |
| `password`          | Login password                                                              |
| `use_ssl`           | Enable SSL for the connection: often not supported (SSL support is partial) |
| `timeout_seconds`   | Request timeout                                                             |
| `watchdog_interval` | Override the global watchdog interval (seconds)                             |

## Successful Torrents

```yaml
defaults:
    delete_policy: "none" # none | immediate | calculated
    ratio_goal: 2.0
    seed_time_seconds: 86400 # 24h
    upload_amount_bytes: 0 # 0 = disabled
    min_seeders: 0
    idle_seconds: 3600 # 1h
    no_availability_seconds: 7200 # 2h
```

** Policy Modes **
| Policy | Behavior |
|--------------|--------------------------------------------------|
| `none` | Never automatically delete torrents |
| `immediate` | Delete immediately after import |
| `calculated` | Delete when conditions are met (AND/OR) |

** Strike System **

```yaml
defaults:
    strike_threshold: 3
    strike_action: "delete" # delete | ignore
    strike_blacklist: false
    policy_blacklist: false
    search_on_delete: false
    require_all_conditions: false
```

| Key                      | Description                                    |
| ------------------------ | ---------------------------------------------- |
| `strike_threshold`       | Number of consecutive stalls before action     |
| `strike_action`          | Delete or ignore when threshold is reached     |
| `strike_blacklist`       | Blacklist the release when deleted by strikes  |
| `policy_blacklist`       | Blacklist the release when deleted by policy   |
| `search_on_delete`       | Tell the ARR to search for a replacement       |
| `require_all_conditions` | AND (true) or OR (false) for calculated policy |

## Problematic Torrents

```yaml
problematic_torrents:
    idle_enabled: false
    idle_seconds: 3600 # 1h
    availability_enabled: false
    availability_seconds: 7200 # 2h
    stalled_enabled: false
    stalled_min_age: 300 # 5m
    stalled_min_progress: 0.05 # 5%
    stalled_strike_threshold: 3
    slow_speed_enabled: false
    slow_speed_kb: 10 # KB/s
    slow_speed_duration: 300 # 5m
    error_state_enabled: false
    max_download_time_hours: 0
    search_on_delete: false
    policy_blacklist: false
```

Only enable the conditions you actually want. They apply to **any** torrent, not just successful imports.

## General Cleanup

```yaml
general_cleanup:
    torrent_age_days: 0 # 0 = disabled
```

Delete torrents older than a number of days, regardless of their state.

## Upgrade Handling

```yaml
defaults:
    upgrade_action: "move_category" # move_category | delete_immediate | do_nothing
    upgrade_category: "upgraded" # Used when action is move_category
```

When a better release is imported, Endarr can either delete the old torrent, move it to a different category, or don't touch it.

## Protection

```yaml
protection:
    tags: ["private", "protected"]
    categories: ["upgraded"]
    tracker_domains: ["*.private-tracker.org"]
```

Torrents matching any of these rules will **never** be automatically deleted.

## Dangerous Extensions

```yaml
dangerous_extensions:
    - ".exe"
    - ".scr"
    - ".lnk"
    - ".com"
    - ".vbs"
    - ".ps1"
```

Files with these extensions cause the torrent to be deleted immediately.

## Watchdog

```yaml
watchdog:
    interval_seconds: 900 # every 15 minutes
```

How often Endarr polls the download client for updates. Per-client overrides are available in the download client config.

## UI Preferences

```yaml
ui_preferences:
    show_advanced: false
    hide_uncategorized_by_default: true
    default_page_size: 50 # 6, 10, 50, etc. - accepts any number 5-250
    confirm_data_deletion: true
    confirm_config_modification: true
    toast_duration_seconds: 5
    log_level: "INFO" # DEBUG, INFO, WARNING, ERROR, CRITICAL
```
