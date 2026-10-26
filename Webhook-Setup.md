# Webhook Setup in \*Arr

Endarr listens for webhook events from your *Arr apps to track torrents from grab through to deletion. You need to add a webhook in each *Arr you want Endarr to work with.

> **Where do I get the key?** On first start Endarr generates an API key and prints it to the container log:
> `docker logs endarr | grep "Generated new API key"`. It is the same key you pasted into the WebUI during onboarding. You can rotate it any time under **Settings → General → Reset API Key** (existing webhook URLs stop working until updated).

## Which URL to use

Each table below uses `http://endarr:7070/arr?apikey=your-secret-key`. That form works when your \*Arr apps and Endarr share a Docker network. Pick the row that matches your setup:

| Setup                                         | URL                                                    |
| --------------------------------------------- | ------------------------------------------------------ |
| \*Arr and Endarr on the same Docker network   | `http://endarr:7070/arr?apikey=your-secret-key`        |
| Endarr behind Caddy ([Quick Start](Quick-Start)) | `https://endarr.home.lan/arr?apikey=your-secret-key` |
| \*Arr installed on the host                   | `http://<server-ip>:7070/arr?apikey=your-secret-key`   |

Only the host changes: the path stays `/arr` and the key stays in the `apikey` query parameter, so you can switch setups by editing the URL in place.

Two things worth knowing when a proxy is in front of Endarr:

- Endarr's CSRF guard only rejects a state-changing request that arrives with a mismatched `Origin` header. \*Arr webhooks are server-to-server calls and never send `Origin`, so they pass through a proxy unchanged.
- If your proxy puts the hostname behind authentication (forward auth, basic auth), exempt the `/arr` path — otherwise the \*Arr **Test** button gets a `401` from the proxy and never reaches Endarr. A plain `reverse_proxy` with no auth wrapper needs nothing.

## Radarr

1. Go to **Settings → Connect**.
2. Click the **[++]** button to add a new notification.
3. Choose **Webhook** from the dropdown.
4. Enter the following:

    | Field                 | Value                                           |
    | --------------------- | ----------------------------------------------- |
    | Name                  | Endarr                                          |
    | URL                   | `http://endarr:7070/arr?apikey=your-secret-key` |
    | Method                | POST                                            |
    | Notification Triggers | On Grab and On File Import                      |

## Sonarr

1. Go to **Settings → Connect**.
2. Click the **[++]** button to add a new notification.
3. Choose **Webhook** from the dropdown.
4. Enter the following:

    | Field                 | Value                                           |
    | --------------------- | ----------------------------------------------- |
    | Name                  | Endarr                                          |
    | URL                   | `http://endarr:7070/arr?apikey=your-secret-key` |
    | Method                | POST                                            |
    | Notification Triggers | On Grab and On Download                         |

## Lidarr

1. Go to **Settings → Connect**.
2. Click the **[++]** button to add a new notification.
3. Choose **Webhook** from the dropdown.
4. Enter the following:

    | Field                 | Value                                           |
    | --------------------- | ----------------------------------------------- |
    | Name                  | Endarr                                          |
    | URL                   | `http://endarr:7070/arr?apikey=your-secret-key` |
    | Method                | POST                                            |
    | Notification Triggers | On Grab and On Download                         |

## Optional `arr_client` parameter

If you run multiple instances of the same ARR type (e.g., two Radarr instances), add `&arr_client=...` to the URL to tell Endarr which instance sent the webhook. The value must match the **Client ID** configured for that ARR in Endarr's Integrations page.

Example for a second Radarr instance (ID `radarr_4k`):

```
http://endarr:7070/arr?apikey=your-secret-key&arr_client=radarr_4k
```

If you have only one instance of each ARR type, you can omit the parameter - Endarr will continue to work as before.

## Blacklisted grabs

When a Grab event's release title matches an entry in Endarr's
blacklist, Endarr refuses the grab and discards it in the *Arr as
well: it matches the event's `downloadId` to the *Arr queue item and
calls the queue blocklist API, which removes the download from your
client and blocklists the release. If the item has already left the
queue (imported or removed by hand), there is nothing left to reject
and Endarr logs a warning instead.

## Testing the Connection

Click **Test** in the webhook configuration dialog. Endarr will respond with a success message if the API key is correct and the URL is reachable.

## Troubleshooting

- Endarr does not show up in the test: check that the Endarr container is running and accessible from the \*Arr container. Try using the IP address instead of the container name.
- Grabs are not being tracked: ensure **On Grab** is checked in the webhook triggers.
- Imports are not being detected: ensure **On Download** or **On File Import** is checked.
