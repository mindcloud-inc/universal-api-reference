# <img src="https://images.mindcloud.co/apps/icons/revel-digital_1775223457955.png" alt="Revel Digital logo" width="28" height="28"> Revel Digital: Universal API

Revel Digital is a digital signage and media distribution platform with REST API access for account, devices, content, scheduling, alerts, reporting, and data tables.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/revelDigital/latest
- **Category:** Website & App Building / CMS
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.reveldigital.com
- **Vendor API docs:** https://developer.reveldigital.com/rest-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Send Commands to Multiple Devices](actions/send-commands-to-multiple-devices.md) | create |  |

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert](actions/get-alert.md) | read |  |
| [List Alerts](actions/list-alerts.md) | read |  |
| [Update Alert](actions/update-alert.md) | update |  |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media Item](actions/get-media-item.md) | read |  |
| [List Media](actions/list-media.md) | read |  |
| [Update Media Item](actions/update-media-item.md) | update |  |

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audit Event](actions/get-audit-event.md) | read |  |
| [List Audit Events](actions/list-audit-events.md) | read |  |

### Datasets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Data Table](actions/create-data-table.md) | create |  |
| [Get Data Table](actions/get-data-table.md) | read |  |
| [List Data Tables](actions/list-data-tables.md) | read |  |
| [Update Data Table](actions/update-data-table.md) | update |  |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device](actions/get-device.md) | read |  |
| [List Devices](actions/list-devices.md) | read |  |
| [Update Device](actions/update-device.md) | update |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Device Groups](actions/list-device-groups.md) | read |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Data Table Row](actions/create-data-table-row.md) | create |  |
| [Delete Data Table Row](actions/delete-data-table-row.md) | delete |  |
| [Get Data Table Row](actions/get-data-table-row.md) | read |  |
| [List Data Table Rows](actions/list-data-table-rows.md) | read |  |
| [Update Data Table Row](actions/update-data-table-row.md) | update |  |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Playlist](actions/get-playlist.md) | read |  |
| [List Playlists](actions/list-playlists.md) | read |  |
| [Replace Playlist](actions/replace-playlist.md) | update |  |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read |  |
| [Update Account](actions/update-account.md) | update |  |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Get Schedule](actions/get-schedule.md) | read |  |
| [List Schedules](actions/list-schedules.md) | read |  |

