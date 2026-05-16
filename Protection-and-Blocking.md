Protection-and-Blocking.md

# Protection & Blocking

Endarr provides several ways to protect torrents from being automatically deleted and to block malicious files before they can do harm.

## Protection

Protection rules ensure that specific torrents are never automatically deleted, even if your policies would otherwise remove them.

The following protection rules are available:

| Rule                          | Description                                                                                     |
| ----------------------------- | ----------------------------------------------------------------------------------------------- |
| - `protected_tags`            | Torrents with any of these qBittorrent tags will never be automatically deleted.                |
| - `protected_categories`      | Torrents in these qBittorrent categories will never be automatically deleted.                   |
| - `protected_tracker_domains` | Torrents that track to these domains (wildcards supported) will never be automatically deleted. |

## Blocking Dangerous Files

Endarr can scan the file list of a torrent when it first appears in your download client. If any file matches the `dangerous_extensions` list, the torrent is deleted immediately and the release is added to the blacklist.

Default list:

```
.exe
.scr
.lnk
.com
.vbs
.ps1
```

You can customise this list in your config.yaml or through the WebUI (Settings → Protection & Blocking).

## Blacklist

A release in the blacklist will never be grabbed by Endarr. If an \*Arr tries to grab a blacklisted release, Endarr rejects it.

You can add entries to the blacklist manually (via the Blacklist page or the Torrents page), or they can be added automatically by Endarr when a problematic torrent is deleted (if you enable the add to blacklist option) or when a dangerous file is detected.

Blacklist entries can optionally have an expiry date after which they will be automatically removed.
