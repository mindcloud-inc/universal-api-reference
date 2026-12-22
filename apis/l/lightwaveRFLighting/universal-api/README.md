# <img src="https://images.mindcloud.co/apps/icons/favicon-shop-lightwaverf-com-48x48_1776436438014.png" alt="LightwaveRF Lighting logo" width="28" height="28"> LightwaveRF Lighting: Universal API

Control and manage LightwaveRF Smart Series structures, zones, rooms, favourites, features, devices, historical data, and webhooks through the Link Plus Public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lightwaveRFLighting/latest
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://shop.lightwaverf.com/
- **Vendor API docs:** https://support.lightwaverf.com/knowledge/link-plus-smart-series-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightwaveRFLighting/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Add Device](actions/add-device.md) | create | Adds a device to LightwaveRF Lighting. |
| [Add LinkPlus](actions/add-link-plus.md) | create | Adds a Link Plus to LightwaveRF Lighting. |
| [Batch Read Features](actions/batch-read-features.md) | read | Retrieves multiple features from LightwaveRF Lighting. |
| [Batch Read Historical Data](actions/batch-read-historical-data.md) | read | Retrieves historical data for multiple features from LightwaveRF Lighting. |
| [Batch Write Features](actions/batch-write-features.md) | update | Updates multiple features in LightwaveRF Lighting. |
| [Delete Device](actions/delete-device.md) | delete | Deletes an existing device from LightwaveRF Lighting. |
| [Get Feature](actions/get-feature.md) | read | Retrieves a feature value from LightwaveRF Lighting. |
| [Read Historical Data](actions/read-historical-data.md) | read | Retrieves historical data from LightwaveRF Lighting. |
| [Set Feature](actions/set-feature.md) | update | Updates a feature value in LightwaveRF Lighting. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Room](actions/create-room.md) | create | Creates a new room in LightwaveRF Lighting. |
| [Create Zone](actions/create-zone.md) | create | Creates a new zone in LightwaveRF Lighting. |
| [Delete Room](actions/delete-room.md) | delete | Deletes an existing room from LightwaveRF Lighting. |
| [Delete Zone](actions/delete-zone.md) | delete | Deletes an existing zone from LightwaveRF Lighting. |
| [Get Favourite](actions/get-favourite.md) | read | Retrieves a favourite from LightwaveRF Lighting. |
| [Get Room](actions/get-room.md) | read | Retrieves a room from LightwaveRF Lighting. |
| [Get Structure](actions/get-structure.md) | read | Retrieves a structure from LightwaveRF Lighting. |
| [Get Zone](actions/get-zone.md) | read | Retrieves a zone from LightwaveRF Lighting. |
| [List Favourites](actions/list-favourites.md) | read | Retrieves configured favourites from LightwaveRF Lighting. |
| [List Hierarchy](actions/list-hierarchy.md) | read | Retrieves hierarchy data from LightwaveRF Lighting. |
| [List Rooms](actions/list-rooms.md) | read | Retrieves available rooms from LightwaveRF Lighting. |
| [List Structures](actions/list-structures.md) | read | Retrieves available structures from LightwaveRF Lighting. |
| [List Zones](actions/list-zones.md) | read | Retrieves available zones from LightwaveRF Lighting. |
| [Update Favourite](actions/update-favourite.md) | update | Updates an existing favourite in LightwaveRF Lighting. |
| [Update Room](actions/update-room.md) | update | Updates an existing room in LightwaveRF Lighting. |
| [Update Zone](actions/update-zone.md) | update | Updates an existing zone in LightwaveRF Lighting. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read | Retrieves user information from LightwaveRF Lighting. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in LightwaveRF Lighting. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from LightwaveRF Lighting. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from LightwaveRF Lighting. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves configured webhooks from LightwaveRF Lighting. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in LightwaveRF Lighting. |

