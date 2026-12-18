Quick-Start.md

# Quick Start

Follow these steps to get Endarr up and running in under five minutes.

## Prerequisites

- Docker installed on your machine (or on a server).
- A running Radarr, Sonarr, Lidarr instance (one or more).
- A supported download client:
    - qBittorrent, Transmission, Deluge, RTorrent, UTorrent, or Flood

The \*Arr apps and download client can be Docker containers, native installations, or a mix. Endarr just needs to be able to reach them over the network.

## 1. Create a Configuration File

Start from the sample configuration provided in the repository:

```bash
wget https://raw.githubusercontent.com/onaforeignshore/endarr/main/config.sample.yaml -O config.yaml
```

Edit config.yaml and set:

- At least one ARR client under `arrs` | uncomment the Radarr example and fill your URL and API key
- At least one download client under `download_clients` | uncomment the qBittorrent example and fill your credentials

> **API key:** you do not need to set `webhook_key` yourself. On first start, Endarr generates a secure random key and prints it to the container log (see step 3). If you prefer to choose your own key, set `webhook_key` in config.yaml before first start — nothing is logged, and onboarding asks you to paste that key instead.

All other sections are commented out. Leave them for now unless you know you need them. You can always adjust settings later through the WebUI.

## 2. Docker Compose

Create a `docker-compose.yml`:

```yaml
services:
    endarr:
        image: ghcr.io/onaforeignshore/endarr:latest
        container_name: endarr
        restart: unless-stopped
        ports:
            - "7070:7070"
        volumes:
            - ./config.yaml:/app/config.yaml
            - ./data:/data
        environment:
            - LOG_LEVEL=INFO
            - LOG_COLOR=true
            - ENDARR_DATA_DIR=/data
```

The example pulls the published image. To run your own build from
source instead, clone and build, then change `image:` to
`endarr:latest`:

```bash
git clone https://github.com/onaforeignshore/endarr.git
cd endarr
docker build -t endarr:latest .
```

Start the container:

```bash
docker compose up -d
```

### Behind a reverse proxy (optional)

Endarr works as-is at `http://localhost:7070`. To reach it through a
name and HTTPS, add one block to your `Caddyfile` and reload:

```caddyfile
endarr.home.lan {
    reverse_proxy localhost:7070
}
```

Keep `7070` published in compose — that is the port the proxy
connects to. Traefik and nginx work too; the repository's
[deployment.md](https://github.com/onaforeignshore/endarr/blob/main/deployment.md)
shows both, including the `Host` header forwarding that CSRF requires.

## 3. First-Run Setup (API Key)

Open the WebUI at `http://localhost:7070` (or your server’s IP or hostname).

On first start, Endarr generated a secure random API key and printed it to the container log. Retrieve it with:

```bash
docker logs endarr | grep "Generated new API key"
```

The Dashboard will show an _onboarding banner_. Click **Set up now**, paste the key from the log, and the WebUI stores it in your browser. The same key is used in your *Arr webhook URLs.

> **Using another address?** The browser saves the key for one address only (scheme, host name and port). If you also open Endarr through a reverse-proxy host name, a LAN IP address, or HTTPS instead of HTTP, that address has its own storage and shows **No API key configured** again. Paste the key once there, or open `https://<your-endarr-host>/ui?apikey=<key>` once; the page saves the key and removes it from the URL. Do not bookmark or share a link that contains the key.

> **Important:** There is deliberately no web page that hands out the API key — anyone on your network could fetch it. The key is only ever shown in the container log. If you lose it, delete the `webhook_key` line from config.yaml and restart the container to generate a new one.
>
> **Note:** mount `config.yaml` read-write — a read-only mount (`:ro`) stops the generated key being saved, so it changes on every restart and every webhook URL breaks. If you need a read-only mount, set `webhook_key` yourself in the file instead.

## 4. Connect Your \*Arr Apps

See the [Webhook Setup](Webhook-Setup) page for step-by-step instructions for Radarr, Sonarr, and Lidarr.

## 5. Configure Your Settings

All configuration is done through the WebUI. Navigate to Settings &rarr; General to review your log level and database backup/restore.
Use the other settings pages (Torrent Handling, Upgrade Handling, Protection & Blocking, Integrations, Watchdog) to fine-tune your seeding policies. Your *Arr API keys and download client passwords are never sent to the browser — leave credential fields blank when editing to keep the stored values.
