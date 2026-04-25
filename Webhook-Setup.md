# Webhook Setup in \*Arr

Endarr listens for webhook events from your *Arr apps to track torrents from grab through to deletion. You need to add a webhook in each *Arr you want Endarr to work with.

## Radarr

1. Go to **Settings → Connect**.
2. Click the **+** button to add a new notification.
3. Choose **Webhook** from the dropdown.
4. Enter the following:

    | Field                 | Value                                           |
    | --------------------- | ----------------------------------------------- |
    | Name                  | Endarr                                          |
    | URL                   | `http://endarr:7070/arr?apikey=your-secret-key` |
    | Method                | POST                                            |
    | Notification Triggers | On Grab and On File Import                      |

> Replace `your-secret-key` with the webhook_key you set in config.yaml.
>
> If your Endarr container is not accessible via the Docker hostname `endarr`, use its IP address or a custom domain.

## Sonarr

1. Go to **Settings → Connect**.
2. Click the **+** button to add a new notification.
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
2. Click the **+** button to add a new notification.
3. Choose **Webhook** from the dropdown.
4. Enter the following:

    | Field                 | Value                                           |
    | --------------------- | ----------------------------------------------- |
    | Name                  | Endarr                                          |
    | URL                   | `http://endarr:7070/arr?apikey=your-secret-key` |
    | Method                | POST                                            |
    | Notification Triggers | On Grab and On Download                         |

## Testing the Connection

Click **Test** in the webhook configuration dialog. Endarr will respond with a success message if the API key is correct and the URL is reachable.

## Troubleshooting

- Endarr does not show up in the test : check that the endarr container is running and accessible from the \*Arr container. Try using the IP address instead of the container name.
- Grabs are not being tracked : ensure **On Grab** is checked in the webhook triggers.
- Imports are not being detected : ensure **On Download** or **On File Import** is checked.
