# Seeding Policies

Endarr enforces seeding policies to decide when a torrent should be deleted after it has been successfully imported. The policies apply only to imported torrents, and they are configured in the Successful Torrents section of your config or through the WebUI (**Settings → Torrent Handling**).

## Policy Modes

Endarr has three policy modes:

| Mode       | Description                                                                                                       |
| ---------- | ----------------------------------------------------------------------------------------------------------------- |
| None       | Never automatically delete torrents. You can still delete them manually from the Torrents page.                   |
| Immediate  | Delete the torrent right after it has been imported by the \*Arr. Useful if you don’t need to seed.               |
| Calculated | Delete the torrent when specified conditions are met. You choose whether ANY or ALL conditions must be satisfied. |

## Conditions

When using the **Calculated** policy, you can add one or more conditions. Endarr supports the following condition types:

| Condition     | Description                                             | Valid Values         |
| ------------- | ------------------------------------------------------- | -------------------- |
| Minimum Ratio | Delete after the torrent reaches this ratio             | example: 2.0         |
| Seed Time     | Delete after the torrent has been seeding for this long | example: 86400 (24h) |

The **Any (OR)** and **All (AND)** radio buttons control whether only one condition needs to be met or all of them.

## Advanced Options

These are hidden by default; click **Show Advanced Options** in the toolbar to reveal them.

| Option                  | Description                                                                                                 |
| ----------------------- | ----------------------------------------------------------------------------------------------------------- |
| Upload Amount           | Delete only after the torrent has uploaded this many bytes.                                                 |
| Minimum Seeders         | Delete only if the swarm currently has at least this many seeders.                                          |
| Idle Timeout            | Delete if the torrent has had no upload activity for this duration (seconds or human-readable, e.g., "1h"). |
| No Availability Timeout | Delete if the torrent has had zero seeds and peers for this duration.                                       |

## Per-ARR Overrides

You can create overrides that apply different policies to specific ARR instances. For example, you could set Radarr to use `Immediate` while Sonarr uses `Calculated` with a high ratio.

In the WebUI, navigate to `Settings → Torrent Handling → ARR Overrides` to configure them. You can add, edit, and delete overrides using the card-based interface.

## Per-Category Overrides

You can also override policies based on the qBittorrent category of the torrent. This is useful for applying different seeding rules to 4K content versus HD content.

Category overrides are defined in the `categories` section of your config.yaml file.

## Per-Tracker Overrides

You can apply different deletion policies per tracker domain. This is useful for private trackers that require a minimum seed ratio or seed time before you delete a torrent (hit-and-run guards).

Per-tracker overrides are defined in the `tracker_overrides.deletion` section of your config.yaml file. Wildcard domains are supported (e.g. `*.what.cd`).

Resolution order: defaults → per-ARR override → per-tracker override → per-category override. The category override still wins on conflict.

Example:

```yaml
tracker_overrides:
  deletion:
    - tracker_domain: "*.what.cd"
      enabled: true
      delete_policy: "calculated"
      deletion_rules:
        operator: "all"
        conditions:
          - type: "ratio"
            threshold: 2.0
        guards:
          - type: "ratio"
            threshold: 1.0
          - type: "time"
            threshold: 86400
```

### Hit-and-Run Guards

A **guard** is a condition that must be satisfied before deletion is allowed, even when the trigger conditions are met. To avoid hit-and-run warnings on private trackers, put `ratio` or `time` conditions in the `guards` list:

- `ratio` guard: allow deletion only once the torrent has reached this ratio.
- `time` guard: allow deletion only once the torrent has seeded for this many seconds.

These reuse the same condition types as the triggers; placing them in `guards` changes their meaning from "delete when met" to "allow deletion only when met".

## Strike System

The strike system is separate from the policy modes. It applies when a torrent is consistently stalled (also a condition controlled by the Problematic Torrents section).

- Strike Threshold: Number of consecutive stalls before action.
- Strike Action: What to do when the threshold is reached (`Delete` or `Ignore`).
- Optionally blacklist the release when deleted by strikes.
- Optionally trigger a search for a replacement.

## Import Mode

`import_mode` (global `defaults` or per-ARR override) tells Endarr how *Arr imports files:

- `copy`: files stay in the download folder; the torrent keeps seeding and normal policy applies.
- `move`: files leave the download folder; the torrent is deleted right after import, triggering search and blocklist if configured.
- `auto` (default): Endarr checks whether the files are still present after import and treats it as `move` or `copy`.

Use `move` only when your *Arr is configured to move (not copy) imports.
