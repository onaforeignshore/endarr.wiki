Dashboard-and-Pages.md

# Dashboard & Pages

Endarr's WebUI provides a clean overview of your torrent lifecycle. Navigate using the left sidebar. On small screens, the sidebar becomes a hamburger menu.

## Dashboard

The default page showing an overview of your system.

- **Stat Cards** – Active torrents, grabs in the last 24h, deletions in the last 24h, and health status.
- **Recent Activity** – A data table showing recent grabs, imports, and deletions with coloured status chips. Filterable by event type (Grabs, Imports, Deletions, Upgrade, Stall Strikes, Blacklist Additions, Malicious File Detections).
- **System Status** – Shows which download and ARR clients are connected and whether the watchdog is running.
- Configuration issues are displayed as a warning banner.

## Activity

Click **Activity** in the sidebar to expand the sub-menu.

### Queue

Shows only active torrents (those that have been matched to a grab and not yet deleted).

- Table: Name, ARR, Size, State, Added. (Columns are sortable, including by ARR.)
- Filter by ARR source (Radarr, Sonarr, Lidarr).
- Action buttons for deleting torrents, marking them as imported, or adding them to the blacklist.

### History

A combined view of grabs, imports, deletions, upgrades, stall strikes, blacklist additions, and malicious file detections.

- Table: Release Title, Status (coloured chip for each event type), ARR, Size, Date.
- Filter by event type.
- Click a row for a detail modal showing all available information.

### Blacklist

Releases that Endarr will ignore when a new grab is received.

- Table: Release Title, ARR, Reason (coloured chip), Blocked At, Expires, Actions.
- Add entries manually with a release title, optional ARR, reason, and expiry date.
- Entries can be removed at any time.

## System

Expands to show sub-pages.

- Logs – View and download log files, clear logs.

## Settings

Expands to show configuration sub-pages.

- General, Torrent Handling, Upgrade Handling, Protection & Blocking, Integrations, Watchdog

### Settings Toolbar

All settings pages now use a unified toolbar at the top of the page.

- Single **Save Changes** button that enables only when a setting has been modified.
- **Show Advanced Options** toggle – hides less commonly used options (e.g., Upload Amount, Minimum Seeders, Database Backup/Restore).
- After a change, the toolbar shows "Save Changes" until you click it, and it will alert you if you try to leave the page without saving.
