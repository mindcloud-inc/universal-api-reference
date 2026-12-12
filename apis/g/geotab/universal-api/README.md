# <img src="https://images.mindcloud.co/apps/icons/geotab_1785526269980.png" alt="Geotab logo" width="28" height="28"> Geotab: Universal API

Manage fleets, assets, users, groups, zones, and operational data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/geotab/latest
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.geotab.com
- **Vendor API docs:** https://developers.geotab.com/myGeotab/introduction/

## Quickstart

Every action below is called through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Authenticate](actions/authenticate.md):

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/geotab/latest/actions/authenticate?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

## Actions (20)

### Asset Group

| Action | Method | Description |
| --- | --- | --- |
| [List Asset Groups](actions/list-asset-groups.md) | GET |  |

### Diagnostic

| Action | Method | Description |
| --- | --- | --- |
| [List Diagnostics](actions/list-diagnostics.md) | GET | Lists diagnostic definitions by name so you can find diagnostic IDs for measurements such as odometer, engine hours, and total idle hours. |

### Exception Event

| Action | Method | Description |
| --- | --- | --- |
| [List Exception Events](actions/list-exception-events.md) | GET | Lists exception events by device, rule, and date range. Use the fleet’s idling rule to retrieve recorded idle intervals and durations. |

### Fill-up

| Action | Method | Description |
| --- | --- | --- |
| [List Fill-Ups](actions/list-fill-ups.md) | GET | Lists Geotab-detected refueling events for a device and date range, including fuel volume when available. |

### Other

| Action | Method | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | GET |  |
| [Count Asset Groups](actions/count-asset-groups.md) | GET |  |
| [Count Assets](actions/count-assets.md) | GET |  |
| [Create Asset](actions/create-asset.md) | POST |  |
| [Create Asset Group](actions/create-asset-group.md) | POST |  |
| [Delete Asset](actions/delete-asset.md) | DELETE |  |
| [Delete Asset Group](actions/delete-asset-group.md) | DELETE |  |
| [Get Asset](actions/get-asset.md) | GET |  |
| [Get Asset Feed](actions/get-asset-feed.md) | GET |  |
| [Get Asset Group](actions/get-asset-group.md) | GET |  |
| [List Assets](actions/list-assets.md) | GET |  |
| [Update Asset](actions/update-asset.md) | PUT |  |
| [Update Asset Group](actions/update-asset-group.md) | PUT |  |

### Rule

| Action | Method | Description |
| --- | --- | --- |
| [List Rules](actions/list-rules.md) | GET | Lists MyGeotab rules. Search by name to find the ID of a rule, such as the fleet’s idling rule. |

### Status Reading

| Action | Method | Description |
| --- | --- | --- |
| [List Status Data](actions/list-status-data.md) | GET | Lists readings for a device and diagnostic over a date range. Geotab may interpolate readings at the date boundaries. |

### Trip

| Action | Method | Description |
| --- | --- | --- |
| [List Trips](actions/list-trips.md) | GET | Lists trips by device and date range, including distance in kilometers and Geotab trip idling duration. |

