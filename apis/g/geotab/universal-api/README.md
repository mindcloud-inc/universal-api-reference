# <img src="https://images.mindcloud.co/apps/icons/geotab_1785526269980.png" alt="Geotab logo" width="28" height="28"> Geotab: Universal API

Manage fleets, assets, users, groups, zones, and operational data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/geotab/latest
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.geotab.com
- **Vendor API docs:** https://developers.geotab.com/myGeotab/introduction/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Authenticate](actions/authenticate.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geotab/actions/authenticate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Asset Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Asset Groups](actions/list-asset-groups.md) | read |  |

### Diagnostic

| Action | Operation | Description |
| --- | --- | --- |
| [List Diagnostics](actions/list-diagnostics.md) | read | Lists diagnostic definitions by name so you can find diagnostic IDs for measurements such as odometer, engine hours, and total idle hours. |

### Exception Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Exception Events](actions/list-exception-events.md) | read | Lists exception events by device, rule, and date range. Use the fleet’s idling rule to retrieve recorded idle intervals and durations. |

### Fill-up

| Action | Operation | Description |
| --- | --- | --- |
| [List Fill-Ups](actions/list-fill-ups.md) | read | Lists Geotab-detected refueling events for a device and date range, including fuel volume when available. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | read |  |
| [Count Asset Groups](actions/count-asset-groups.md) | read |  |
| [Count Assets](actions/count-assets.md) | read |  |
| [Create Asset](actions/create-asset.md) | create |  |
| [Create Asset Group](actions/create-asset-group.md) | create |  |
| [Delete Asset](actions/delete-asset.md) | delete |  |
| [Delete Asset Group](actions/delete-asset-group.md) | delete |  |
| [Get Asset](actions/get-asset.md) | read |  |
| [Get Asset Feed](actions/get-asset-feed.md) | read |  |
| [Get Asset Group](actions/get-asset-group.md) | read |  |
| [List Assets](actions/list-assets.md) | read |  |
| [Update Asset](actions/update-asset.md) | update |  |
| [Update Asset Group](actions/update-asset-group.md) | update |  |

### Rule

| Action | Operation | Description |
| --- | --- | --- |
| [List Rules](actions/list-rules.md) | read | Lists MyGeotab rules. Search by name to find the ID of a rule, such as the fleet’s idling rule. |

### Status Reading

| Action | Operation | Description |
| --- | --- | --- |
| [List Status Data](actions/list-status-data.md) | read | Lists readings for a device and diagnostic over a date range. Geotab may interpolate readings at the date boundaries. |

### Trip

| Action | Operation | Description |
| --- | --- | --- |
| [List Trips](actions/list-trips.md) | read | Lists trips by device and date range, including distance in kilometers and Geotab trip idling duration. |

