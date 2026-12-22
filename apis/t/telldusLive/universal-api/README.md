# <img src="https://images.mindcloud.co/apps/icons/telldus-logo-primary-black_1776821091703.png" alt="Telldus Live! logo" width="28" height="28"> Telldus Live!: Universal API

Control devices and monitor sensors with Telldus Live!

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/telldusLive/latest
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://telldus.com/en/pages/telldus-live
- **Vendor API docs:** https://developer.telldus.com/wiki/Guides/Telldus%20Live%20API

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Clients](actions/list-clients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/telldusLive/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [List Clients](actions/list-clients.md) | read | Retrieves your clients from Telldus Live!. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List Devices](actions/list-devices.md) | read | Retrieves your devices from Telldus Live!. |
| [List Events](actions/list-events.md) | read | Retrieves your events from Telldus Live!. |
| [List Modes](actions/list-modes.md) | read | Retrieves your modes from Telldus Live!. |
| [List Rooms](actions/list-rooms.md) | read | Retrieves your rooms from Telldus Live!. |
| [List Sensors](actions/list-sensors.md) | read | Retrieves your sensors from Telldus Live!. |

