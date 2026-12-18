FAQ.md

# FAQ

## What is the purpose of the `category` field in Download Client configuration?

The `category` field serves two purposes:

1. **Torrent Organisation** – When Endarr adds a torrent (or when an \*Arr sends a grab), it assigns that category to the torrent in the download client. This keeps your client organised (e.g., separate categories for Radarr, Sonarr, Lidarr, or by quality profile).

2. **Policy Overrides** – You can define per-category deletion policies in config.yaml under the `categories` key. For example, you might set a higher ratio requirement for 4K content than for HD. The watchdog applies the appropriate policy based on the torrent's category.

## Can I run Endarr outside of Docker?

Endarr is primarily designed as a Docker container. However, it can be run directly with Python if you install the dependencies listed in `requirements.txt` and set the required environment variables. The Docker image is the recommended and supported method.

## Why are my torrents not being tracked?

Check the following:

1. Did you add the webhook in your \*Arr apps? See [Webhook Setup](Webhook-Setup).
2. Is the Endarr container accessible from your \*Arr containers? Try using the IP address rather than a hostname.
3. Check the Endarr logs (System ↔ Logs) for any errors.
4. Ensure that the API keys in your config.yaml match the keys in the webhook URLs.

## What is the default deletion policy?

The default policy is `None`, which means Endarr will **never** automatically delete any torrents. You must explicitly configure a deletion policy (Immediate, Calculated, or Problematic Torrent conditions) for Endarr to delete anything.

## Where do I find my API key? Is there a page that shows it?

On first start the key is printed to the container log: `docker logs endarr | grep "Generated new API key"`. There is deliberately **no** web page or unauthenticated API endpoint that returns the key — anyone on your network could fetch it and gain full control of your download clients. After onboarding, the browser remembers the key; the key is also visible under **Settings → General** (authenticated only) and can be rotated there.

If you lose the key entirely: stop the container, delete the `webhook_key` line from config.yaml, and start again — a new key is generated and logged.

## Why does another address say "No API key configured"?

The WebUI saves the key in your browser's local storage. Browsers keep that storage separate for each address: a different host name (for example `endarr.home.lan` vs `endarr.simpati.co.place` vs the server's IP), a different port, or a switch from HTTP to HTTPS counts as a new address. The key is not lost. Paste it once at the new address, or open `https://<your-endarr-host>/ui?apikey=<key>` once there; the WebUI saves it and removes it from the URL. Use **Settings → General** on an address that already works to see the key. This is expected: the key is never fetched from the server without authentication.

## Why did my *Arr API keys / client passwords disappear from the settings page?

They haven't. For security, Endarr never sends stored credentials to the browser — credential fields appear **empty** when you edit a client. Leave them blank and save to keep the stored values; only type something if you want to replace them.

## Why are my `upload` or `seeders` conditions never triggering?

Those triggers depend on fields some download clients don't expose. Each adapter hard-codes what its API cannot supply: uTorrent reports no cumulative upload, last activity or seeding time, so `upload`, `idle` and `time` never fire there; rTorrent and Flood report no seeding time, so `time` never fires there either. qBittorrent, Deluge and Transmission supply all three. Note also that `seeders` fires when the swarm has **drained** (seeds ≤ threshold) — if you meant "don't delete until seeded enough", use the `min_seeders` **guard** instead.

## How do I back up my configuration?

Your configuration is stored in the file you mounted at `/app/config.yaml`. To back it up, simply copy that file from your host. The database (SQLite) can be backed up and restored from the WebUI under **Settings → General → Database Maintenance**.
