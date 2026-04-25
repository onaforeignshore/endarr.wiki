# FAQ

## What is the purpose of the `category` field in Download Client configuration?

The `category` field serves two purposes:

1. **Torrent Organisation** – When Endarr adds a torrent (or when an \*Arr sends a grab), it assigns that category to the torrent in the download client. This keeps your client organised (e.g., separate categories for Radarr, Sonarr, Lidarr, or by quality profile).

2. **Policy Overrides** – You can define per-category deletion policies in config.yaml under the `categories` key. For example, you might set a higher ratio requirement for 4K content than for HD. The watchdog applies the appropriate policy based on the torrent's category.

**Important:** The `category` field does **not** allow you to create multiple logical "instances" of the same physical download client. If you add two download client entries pointing to the same host and port, both watchdogs will poll the same client and see all torrents, leading to duplicate processing and conflicting actions. Endarr is designed for a 1:1 relationship between a configured download client entry and an actual download client instance.

## Can I run Endarr outside of Docker?

Endarr is primarily designed as a Docker container. However, it can be run directly with Python if you install the dependencies listed in `requirements.txt` and set the required environment variables. The Docker image is the recommended and supported method.

## Why are my torrents not being tracked?

Check the following:

1. Did you add the webhook in your \*Arr apps? See [Webhook Setup](Webhook-Setup).
2. Is the Endarr container accessible from your \*Arr containers? Try using the IP address rather than a hostname.
3. Check the Endarr logs (System → Logs) for any errors.
4. Ensure that the API keys in your config.yaml match the keys in the webhook URLs.

## What is the default deletion policy?

The default policy is `None`, which means Endarr will **never** automatically delete any torrents. You must explicitly configure a deletion policy (Immediate, Calculated, or Problematic Torrent conditions) for Endarr to delete anything.

## How do I back up my configuration?

Your configuration is stored in the file you mounted at `/app/config.yaml`. To back it up, simply copy that file from your host. The database (SQLite) can be backed up and restored from the WebUI under Settings → General → Database Maintenance.
