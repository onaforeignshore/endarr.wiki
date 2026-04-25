# Dashboard & Pages

Endarr's WebUI provides a clean overview of your torrent lifecycle. Navigate using the left sidebar.

## Dashboard

The default page showing an overview of your system.

- **Stat Cards** – Active torrents, grabs in the last 24h, deletions in the last 24h, and health status.
- **Recent Activity** - A feed of recent grabs, imports, and deletions. Filterable by event type.
- **System Status** – Shows which download and ARR clients are connected and whether the watchdog is running.
- Configuration issues are displayed as a warning banner.

## Torrents

Displays all torrents tracked by Endarr.

- Filterable by status (active/deleted) and category.
- Shows the torrent name, category, when it was added and imported.
- Action buttons for deleting the torrent from the download client or adding it to the blacklist.

## Grabs

All grab events received from ARR webhooks.

- Filterable by ARR source.
- Shows release title, media type, indexer, quality, size, and when it was grabbed.
- Status badges indicate whether the grab is pending, matched to a torrent, or blacklisted.

## Downloads

Torrents that have been imported by ARR apps.

- Shows release title, category, import date, deletion date, reason for deletion, and current state.

- The Current State column shows whether the torrent is still active or has been deleted.

## Blacklist

Releases that Endarr will ignore when a new grab is received.

- Add entries manually with a release title, optional ARR target, reason, and expiry date.
- Entries can be removed at any time.

## System

Expands to show sub-pages.

- Logs - View and download log files, clear logs.

## Settings

Expands to show configuration sub-pages.

- General, Torrent Handling, Upgrade Handling, Protection & Blocking, Integrations, Watchdog.
