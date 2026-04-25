# System & Logs

The System page provides access to log files and system controls.

## Log Files

Endarr writes logs to a rotating set of files in the `/data` directory.

**To view or download logs:**

1. Navigate to **System → Logs**.
2. A table shows all log files with their size and last modified date.
3. Click **Download** to save a log file to your machine.

**To clear logs:**

- Click the **Clear** button. This deletes all rotated log files and creates a fresh empty one.
- A confirmation dialog will appear before clearing.

> Log files are also available directly in the /data volume if you need to access them outside the WebUI.

## Restart and Shutdown

The top bar menu (see the User icon) provides:

- **Restart** – Restarts Endarr. In Docker, the container will be replaced by the restart policy.
- **Shutdown** - Stops Endarr. Only available when Endarr is **not** running inside Docker (standalone installations).

> Both actions require confirmation before executing.
