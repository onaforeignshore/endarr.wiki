Problematic-Torrents.md

# Problematic Torrents

Endarr can detect and handle torrents that are stalled, slow, or unhealthy, even before they have been imported. These settings apply to **all** tracked torrents, not just successful downloads.

## Conditions

Each condition has an enable checkbox and optional parameters. When enabled, the condition can trigger deletion of the torrent.

| Condition                   | Description                                                                        | Parameters                              |
| --------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------- |
| Idle Timeout                | Delete the torrent if it has had no upload activity for the specified duration.    | Idle Time (e.g., "h", "90m")            |
| No Availability             | Delete the torrent if it has had no seeds and no peers for the specified duration. | Availability Timeout (e.g, "2h")        |
| Stalled Download Cleanup    | Delete torrents that are stuck at low progress and accumulate strikes.             | Min Age, Min Progress, Strike Threshold |
| Slow Download Speed Cleanup | Delete torrents that have been downloading below a minimum speed for too long.     | Min Speed (KB/s), Max Duration          |
| Error State                 | Move torrents to a "problematic" category and keep their files when they enter an error state (non-destructive). | No parameters                           |

## Post-Deletion Actions

For each problematic torrent that is deleted, you can enable two additional actions:

- **Search for replacement on deletion** – Tells the \*Arr to search for a new release when a problematic torrent is deleted.
- **Add to blacklist on deletion** – Prevents the release from being grabbed again.

## Example

If you enable **Idle Timeout** with an idle time of 60 minutes, Endarr will check all torrents during each watchdog cycle. If a torrent has had no upload activity for the last 60 minutes, it will be deleted.

> The **Maximum Download Time** and **Torrent Age** are hidden under **Show Advanced Options**. They provide a way to delete torrents based on age rather than tracker conditions.
