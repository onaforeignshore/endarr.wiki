# Configuration

Endarr is configured through a single `config.yaml` file (the name doesn’t matter; it’s the mounted path that counts). The repository provides a fully commented [config.sample.yaml](https://github.com/onaforeignshore/endarr/blob/main/config.sample.yaml) that you can copy and edit.

All time-based settings accept seconds or **human-readable strings** like `2h`, `90m`, `1d 3h`. They are always normalised to seconds internally. Progress values (`stalled_min_progress`) can be given as a fraction (0.0–1.0) or a percentage (>1).

## Sections

- [Arr Clients](#arr-clients)
- [Download Clients](#download-clients)
- [Successful Torrents](#successful-torrents)
- [Problematic Torrents](#problematic-torrents)
- [General Cleanup](#general-cleanup)
- [Upgrade Handling](#upgrade-handling)
- [Protection](#protection)
- [Dangerous Extensions](#dangerous-extensions)
- [Dry Run / Test Mode](#dry-run--test-mode)
- [Watchdog](#watchdog)
- [Pending Imports Cleanup](#pending-imports-cleanup)
- [UI Preferences](#ui-preferences)

## Arr Clients

Each ARR client must have a unique `id` (URL-safe, e.g., `radarr_1`). This id is used in the webhook `arr_client` parameter when you have multiple instances of the same type.

```yaml
arrs:
    - id: radarr_1
      type: radarr
      name: "Radarr"
      enabled: true
      url: "http://radarr:7878"
      api_key: "your-radarr-api-key"
```

| Key       | Description                                           |
| --------- | ----------------------------------------------------- |
| `id`      | Unique identifier (used for overrides and arr_client) |
| `type`    | radarr, sonarr, lidarr                                |
| `name`    | Friendly name for the WebUI                           |
| `enabled` | true, false                                           |
| `url`     | ARR API URL (url to the arr service)                  |
| `api_key` | API key from the ARR (**Settings → General**)         |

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
      # watchdog_interval: 900     # optional override
```

| Key                 | Description                                                  |
| ------------------- | ------------------------------------------------------------ |
| `id`                | Unique identifier (used for overrides)                       |
| `type`              | qbittorrent, transmission, deluge, rtorrent, utorrent, flood |
| `name`              | Friendly name for the WebUI                                  |
| `enabled`           | true, false                                                  |
| `host`              | Hostname, IP, or FQDN of the client                          |
| `port`              | Port number (defaults vary by client)                        |
| `username`          | Login username                                               |
| `password`          | Login password                                               |
| `use_ssl`           | Enable SSL for the connection (often not supported)          |
| `timeout_seconds`   | Request timeout                                              |
| `watchdog_interval` | Override the global watchdog interval (seconds)              |

## Successful Torrents

Legacy fields (`ratio_goal`, `seed_time_seconds`, `upload_amount_bytes`, `min_seeders`, `idle_seconds`, `no_availability_seconds`) are **deprecated** and have been removed from the default configuration. If your old config still contains them, Endarr shows a deprecation banner and offers a one-click migration that converts them to the **Calculated** policy (below) while preserving comments:

- `ratio_goal`, `seed_time_seconds`, `idle_seconds`, `no_availability_seconds` become **trigger conditions**.
- `min_seeders` and `upload_amount_bytes` become **guards** – deletion is only allowed once those thresholds are reached, exactly as they behaved before (they were never "delete when" triggers).

```yaml
defaults:
    delete_policy: "none" # none | immediate | calculated
    operator: "any" # "any" (OR) or "all" (AND)
```

#### Policy Modes

| Policy       | Description                                       |
| ------------ | ------------------------------------------------- |
| `none`       | Never automatically delete torrents               |
| `immediate`  | Delete immediately after import                   |
| `calculated` | Delete when specified conditions are met (AND/OR) |

#### Calculated Policy (`deletion_rules`)

Usually edited in the WebUI (**Settings → Torrent Handling**), but you can write it by hand:

```yaml
defaults:
    delete_policy: "calculated"
    deletion_rules:
        operator: "any" # "any" (OR) or "all" (AND) across the trigger conditions
        conditions: # triggers – when met (per operator), the torrent is deleted
            - type: "ratio"
              threshold: 2.0
            - type: "time"
              threshold: 86400
        guards: # constraints – deletion is ALLOWED only when ALL guards are met
            - type: "min_seeders"
              threshold: 5
            - type: "min_upload"
              threshold: 1073741824
```

| Condition type   | Meaning                                    | Fires when                     |
| ---------------- | ------------------------------------------ | ------------------------------ |
| `ratio`          | Share ratio reached                        | ratio ≥ threshold              |
| `time`           | Seeded long enough                         | seeding time ≥ threshold (s)   |
| `idle`           | No longer uploading                        | upload speed 0 and idle ≥ threshold (s) |
| `availability`   | No seeds or peers for a while              | 0 seeds+peers for ≥ threshold (s) |
| `upload`         | Uploaded enough data                       | uploaded ≥ threshold (bytes)   |
| `seeders`        | Swarm has drained                          | connected seeds ≤ threshold    |
| `min_seeders`    | **Guard only** – don't delete while swarm is healthy | seeds ≥ threshold     |
| `min_upload`     | **Guard only** – don't delete before enough upload   | uploaded ≥ threshold (bytes) |

A torrent is deleted when the **conditions** are met (per `operator`) **and** every **guard** passes. Guards also apply to the `immediate` policy and to per-ARR/per-category overrides that declare them.

#### Policy Overrides

Policies resolve in order: global **defaults** → per-ARR override (`arrs_overrides.deletion`, matched by ARR `id`) → per-category override (`categories.<name>`). The first matching ARR override wins; category rules are merged on top and win on conflicting keys.

```yaml
arrs_overrides:
    deletion:
        - arr_id: radarr_1
          enabled: true
          delete_policy: "calculated"
          deletion_rules:
              operator: "all"
              conditions:
                  - type: "ratio"
                    threshold: 5.0
          ignored_error_messages: []
          # Any problematic_torrents key can also be overridden here, e.g.
          # error_state_enabled: true
          # max_download_time_hours: 24

categories:
    4k:
        delete_policy: "calculated"
        deletion_rules:
            operator: "any"
            conditions:
                - type: "ratio"
                  threshold: 8.0
```

#### Strike System

```yaml
defaults:
    strike_threshold: 3
    strike_action: "delete" # delete | ignore
    strike_blacklist: false
    policy_blacklist: false
    search_on_delete: false
```

| Key                | Description                                   |
| ------------------ | --------------------------------------------- |
| `strike_threshold` | Number of consecutive stalls before action    |
| `strike_action`    | Delete or ignore when threshold is reached    |
| `strike_blacklist` | Blacklist the release when deleted by strikes |
| `policy_blacklist` | Blacklist the release when deleted by policy  |
| `search_on_delete` | Tell the ARR to search for a replacement      |

#### Import Mode

```yaml
defaults:
    import_mode: "auto"  # copy | move | auto
```

| Value  | Meaning                                                                                          |
| ------ | ------------------------------------------------------------------------------------------------ |
| `copy` | *Arr copies files into the media folder; the torrent keeps seeding and normal seeding policy applies |
| `move` | *Arr moves files out of the download folder; the torrent is deleted right after import (with search/blocklist if configured) |
| `auto` | Endarr detects whether the files are still present after import and treats it as `move` or `copy` accordingly (default) |

## Safety

```yaml
max_deletable_percentage: 0   # 0 = disabled
```

Maximum percentage of torrents that may be deleted in a single watchdog cycle. Helps prevent mass deletion from a bad policy or a transient tracker outage. `0` disables the cap.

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
    ignored_error_messages: [] # Error text substrings to ignore (case-insensitive)
    max_download_time_hours: 0
    search_on_delete: false
    policy_blacklist: false
```

## General Cleanup

```yaml
general_cleanup:
    torrent_age_days: 0 # 0 | disabled
```

## Upgrade Handling

```yaml
defaults:
    upgrade_action: "move_category" # move_category | delete_immediate | do_nothing
    upgrade_category: "upgraded" # Used when action is move_category
```

## Protection

```yaml
protection:
    tags: ["private", "protected"]
    categories: ["upgraded"]
    tracker_domains: ["*.private-tracker.org"]
```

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

## Dry Run / Test Mode

Validate your policies without changing anything. When `dry_run` is true the watchdog logs what it **would** delete (idle, availability, slow speed, stalled strikes, policy, age, error state, malicious) but performs no deletions, blocklisting, searches or category moves.

```yaml
dry_run: false
dry_run_track_state: false
```

| Key                    | Description                                                                                                      |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `dry_run`              | When true, log deletion decisions but take no destructive action                                                 |
| `dry_run_track_state`  | When true (only meaningful with `dry_run: true`), still track stall strikes and speed-below-threshold timestamps so speed-threshold and stalled-strike deletions can be reported. State is mutated but nothing is deleted. Default false keeps validation fully read-only. |

## Watchdog

```yaml
watchdog:
    interval_seconds: 900 # every 15 minutes
```

## Retry

```yaml
retry:
    arr_retries: 3
    arr_base_delay: 0.5
    arr_factor: 2.0
    watchdog_retries: 2
    watchdog_base_delay: 1.0
    watchdog_factor: 2.0
```

## Pending Imports Cleanup

Delete pending import records after this many hours (default 1). They are created when a Download webhook arrives before the torrent appears in the client.

```yaml
pending_imports_cleanup_hours: 1
```

## UI Preferences

```yaml
ui_preferences:
    show_advanced: false
    hide_uncategorized_by_default: true
    default_page_size: 50 # 50, 100, 200 (or any number 5-250)
    confirm_data_deletion: true
    confirm_config_modification: true
    toast_duration_seconds: 5
    log_level: "INFO" # DEBUG, INFO, WARNING, ERROR, CRITICAL
```
