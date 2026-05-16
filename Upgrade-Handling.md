Upgrade-Handling.md

# Upgrade Handling

When a better release (upgrade) is imported by an \*Arr, Endarr can manage the old torrent automatically based on your settings.

## Actions

    Three actions are available:

| Action             | Description                                 |
| ------------------ | ------------------------------------------- |
| Do nothing         | Leave the old torrent as is.                |
| Move to category   | Move the old torrent to a specific category |
| Delete immediately | Delete the old torrent and its files        |

## Configuration

In config.yaml:

```yaml
defaults:
    upgrade_action: "move_category" # "delete_immediate", "do_nothing"
    upgrade_category: "upgraded" # used when action is "move_category"
```

Or through the WebUI (Settings → Upgrade Handling).

## Per-ARR Overrides

You can override the global upgrade action for specific ARR instances. For example, you might want Radarr to move the old torrent to a special "movies-upgraded" category, while Sonarr just leaves them alone.

Set these overrides in Settings — Upgrade Handling — ARR Overrides. The overrides are card-based (no separate button).

## Notes

- The old torrent is handled **at the moment the new release is imported**, not during regular watchdog cycles.
- If the old torrent is protected (by tag, category, or tracker domain), it will not be deleted even if the action is Delete immediately.
