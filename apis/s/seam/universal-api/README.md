# <img src="https://images.mindcloud.co/apps/icons/seam_1774551103220.png" alt="Seam logo" width="28" height="28"> Seam: Universal API

Universal API for smart locks, access systems, thermostats, noise sensors, and related access-control workflows through Seam.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/seam/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.seam.co/
- **Vendor API docs:** https://docs.seam.co/latest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Workspace](actions/get-workspace.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seam/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Connect Webview

| Action | Operation | Description |
| --- | --- | --- |
| [Create Connect Webview](actions/create-connect-webview.md) | create | Creates a new connect webview in Seam. |
| [Get Connect Webview](actions/get-connect-webview.md) | read | Retrieves a connect webview from Seam. |
| [List Connect Webviews](actions/list-connect-webviews.md) | read | Retrieves a list of connect webviews from Seam. |

### Connected Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connected Account](actions/get-connected-account.md) | read | Retrieves a connected account from Seam. |
| [List Connected Accounts](actions/list-connected-accounts.md) | read | Retrieves a list of connected accounts from Seam. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device](actions/get-device.md) | read | Retrieves a device from Seam by ID or name. |
| [List Devices](actions/list-devices.md) | read | Retrieves a list of devices from Seam. |

### Device Provider

| Action | Operation | Description |
| --- | --- | --- |
| [List Device Providers](actions/list-device-providers.md) | read | Retrieves a list of device providers from Seam. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Seam. |
| [List Events](actions/list-events.md) | read | Retrieves a list of events from Seam. |

### Lock

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lock](actions/get-lock.md) | read | Retrieves a lock from Seam. |
| [List Locks](actions/list-locks.md) | read | Retrieves a list of locks from Seam. |

### Noise Sensor

| Action | Operation | Description |
| --- | --- | --- |
| [List Noise Sensors](actions/list-noise-sensors.md) | read | Retrieves a list of noise sensors from Seam. |

### Phone

| Action | Operation | Description |
| --- | --- | --- |
| [List Phones](actions/list-phones.md) | read | Retrieves a list of phones from Seam. |

### Thermostat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Thermostat](actions/get-thermostat.md) | read |  |
| [List Thermostats](actions/list-thermostats.md) | read | Retrieves a list of thermostats from Seam. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Seam. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Seam. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Seam. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves a list of webhooks from Seam. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Seam. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves the current workspace from Seam. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves a list of workspaces from Seam. |

