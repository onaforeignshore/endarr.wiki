Torrent-Lifecycle.md

# Torrent Lifecycle

Endarr tracks a torrent from the moment it is grabbed by an \*Arr until it is deleted from your download client. Here is the process step by step.

## 1. Grab

A release is sent to Endarr via webhook when an \*Arr grabs it.

- Endarr records the release title, which ARR grabbed it, and the timestamp.
- The grab status starts as **Pending**.
- If the release is in the Blacklist, the grab is rejected and marked **Blacklisted**.

## 2. Matching

The watchdog checks the download client for new torrents.

- When a new torrent appears, Endarr tries to match it to a recent grab.
- Matching uses normalised release titles to account for formatting differences, including dashes, scene groups, and emojis.
- Once matched, the grab status changes to **Matched**.
- Unmatched torrents are marked ignored but are re-checked periodically if their name updates. A re-match only happens when the grab is not already linked to another download; otherwise the torrent stays ignored.
- An ignored torrent can be linked to a matching grab manually from the queue with "Claim matching grab". This only succeeds when that grab's previous owner is already deleted or imported, so two active torrents never share one grab.
- If no local grab matches, Endarr can also check the matching *Arr download queue for a release with the same title. Queue items are shown as candidates for confirmation before anything is linked.

## 3. Monitoring

The watchdog periodically checks each tracked torrent.

- File scanning checks for dangerous extensions. If found, the torrent is deleted immediately and blacklisted.
- Problematic torrent checks are run (idle, availability, stalled, slow speed, error state).
- Stalled downloads accumulate strikes and can be deleted when the threshold is reached.

## 4. Import

When an \*Arr imports a download, a webhook event updates the torrent.

- The torrent is marked as imported.
- If this is an upgrade, the previous torrent is handled according to the upgrade policy (move, delete, or do nothing).

## 5. Decommissioning

The watchdog checks whether the seeding policy has been met.

- For **Immediate** policy: the torrent is deleted right after import, without triggering a replacement search or blocklisting the release.
- For **Calculated** policy: the watchdog checks seeding conditions (ratio, time, idle, availability) and deletes when they are met.
- The **Strike System** also applies: stalled torrents accumulate strikes and are deleted when the threshold is reached.
- Protected torrents (tags, categories, tracker domains) are never automatically deleted.
- Ignored (still unmatched) torrents that have been imported are handled the same way: they follow the import-completed deletion flow (immediate / move / auto), honoring dry-run and the safety cap.

## 6. Deletion

When a torrent is deleted:

- The torrent is removed from the download client (with optional file deletion). Error-state torrents are an exception: they are moved to a "problematic" category and their files are kept.
- The deletion is recorded with a reason (policy met, upgraded, stalled strikes, malicious, manual).
- Optionally, a new search can be triggered in the \*Arr to find a replacement.
- Optionally, the release can be added to the blacklist.

## Delete Reasons

| Reason                | Description                                     |
| --------------------- | ----------------------------------------------- |
| `manual`              | User deleted the torrent via the WebUI          |
| `policy_met`          | Deletion policy conditions were met             |
| `stalled_strikes`     | Stalled torrent reached the strike threshold    |
| `upgraded`            | Replaced by a better release                    |
| `malicious`           | Contained dangerous files                       |
| `stalled`             | Torrent was stalled and couldn’t be completed   |
| `slow_download_speed` | Download speed fell below the minimum threshold |
| `torrent_age`         | Torrent exceeded the maximum age                |
| `error_state`         | Torrent entered an error state                  |
| `max_download_time`   | Exceeded the maximum download time              |
