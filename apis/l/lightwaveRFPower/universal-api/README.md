# <img src="https://images.mindcloud.co/apps/icons/favicon-lightwaverf-com-48x48_1777315559811.png" alt="LightwaveRF Power logo" width="28" height="28"> LightwaveRF Power: Universal API

Control and manage LightwaveRF Smart Series power devices, structures, rooms, zones, favourites, feature values, device pairing, and historical data through the Link Plus Public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lightwaveRFPower/latest
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lightwaverf.com
- **Vendor API docs:** https://support.lightwaverf.com/knowledge/link-plus-smart-series-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Structures](actions/list-structures.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightwaveRFPower/actions/list-structures/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Add Device](actions/add-device.md) | create | Creates a new device in LightwaveRF Power. |
| [Add LinkPlus](actions/add-link-plus.md) | create | Adds a Link Plus device in LightwaveRF Power. |
| [Batch Read Features](actions/batch-read-features.md) | read | Retrieves multiple features from LightwaveRF Power. |
| [Batch Read Historical Data](actions/batch-read-historical-data.md) | read | Retrieves historical data for multiple devices in LightwaveRF Power. |
| [Batch Write Features](actions/batch-write-features.md) | update | Updates multiple features in LightwaveRF Power. |
| [Delete Device](actions/delete-device.md) | delete | Deletes an existing device from LightwaveRF Power. |
| [Get Feature](actions/get-feature.md) | read | Retrieves a feature from LightwaveRF Power. |
| [Read Historical Data](actions/read-historical-data.md) | read | Retrieves historical data from LightwaveRF Power. |
| [Set Feature](actions/set-feature.md) | update | Updates a feature in LightwaveRF Power. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Room](actions/create-room.md) | create | Creates a new room in LightwaveRF Power. |
| [Create Zone](actions/create-zone.md) | create | Creates a new zone in LightwaveRF Power. |
| [Delete Room](actions/delete-room.md) | delete | Deletes an existing room from LightwaveRF Power. |
| [Delete Zone](actions/delete-zone.md) | delete | Deletes an existing zone from LightwaveRF Power. |
| [Get Favourite](actions/get-favourite.md) | read | Retrieves a favourite from LightwaveRF Power. |
| [Get Room](actions/get-room.md) | read | Retrieves a room from LightwaveRF Power. |
| [Get Structure](actions/get-structure.md) | read | Retrieves a structure from LightwaveRF Power. |
| [Get Zone](actions/get-zone.md) | read | Retrieves a zone from LightwaveRF Power. |
| [List Favourites](actions/list-favourites.md) | read | Retrieves favourites from LightwaveRF Power. |
| [List Hierarchy](actions/list-hierarchy.md) | read | Retrieves the structure hierarchy from LightwaveRF Power. |
| [List Rooms](actions/list-rooms.md) | read | Retrieves rooms from LightwaveRF Power. |
| [List Structures](actions/list-structures.md) | read | Retrieves structures from LightwaveRF Power. |
| [List Zones](actions/list-zones.md) | read | Retrieves zones from LightwaveRF Power. |
| [Update Favourite](actions/update-favourite.md) | update | Updates an existing favourite in LightwaveRF Power. |
| [Update Room](actions/update-room.md) | update | Updates an existing room in LightwaveRF Power. |
| [Update Zone](actions/update-zone.md) | update | Updates an existing zone in LightwaveRF Power. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read | Retrieves user info from LightwaveRF Power. |

