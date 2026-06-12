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

- `webhook_key` | a strong random string (used in webhook URLs)
- At least one ARR client under `arrs` | uncomment the Radarr example and fill your URL and API key
- At least one download client under `download_clients` | uncomment the qBittorrent example and fill your credentials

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
            - ./config.yaml:/app/config.yaml:ro
            - ./data:/data
        environment:
            - LOG_LEVEL=INFO
            - LOG_COLOR=true
            - ENDARR_DATA_DIR=/data
```

Start the container:

```bash
docker compose up -d
```

## 3. First-Run Setup

Open the WebUI at `http://localhost:7070` (or your server’s IP or hostname).

Reason: you haven’t set an API key yet, the Dashboard will show an _onboarding banner_. Click **Set up now** to generate your API key and store it automatically.

> **Important:** All API requests (including webhooks from \*Arr apps) are rejected until you generate an API key. The onboarding flow walks you through this.

## 4. Connect Your \*Arr Apps

See the [Webhook Setup](Webhook-Setup) page for step-by-step instructions for Radarr, Sonarr, and Lidarr.

## 5. Configure Your Settings

All configuration is done through the WebUI. Navigate to Settings &rarr; General to review your API key, log level, and database backup/restore.
Use the other settings pages (Torrent Handling, Upgrade Handling, Protection & Blocking, Integrations, Watchdog) to fine-tune your seeding policies.
