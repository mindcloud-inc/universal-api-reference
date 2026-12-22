# <img src="https://images.mindcloud.co/apps/icons/ubidots-icon_1778103710488.png" alt="Ubidots logo" width="28" height="28"> Ubidots: Universal API

Ubidots is an industrial IoT platform for managing devices, variables, dashboards, events, organizations, users, and time-series device data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ubidots/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ubidots.com
- **Vendor API docs:** https://docs.ubidots.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get all Devices](actions/get-all-devices.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ubidots/actions/get-all-devices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [Get all Dashboards](actions/get-all-dashboards.md) | read |  |
| [Get Dashboard](actions/get-dashboard.md) | read |  |

### Dashboard Model

| Action | Operation | Description |
| --- | --- | --- |
| [Export Dashboard Model](actions/export-dashboard-model.md) | read |  |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [Get all Devices](actions/get-all-devices.md) | read |  |
| [Get Device](actions/get-device.md) | read |  |
| [Get Organization Device](actions/get-organization-device.md) | read |  |
| [Get Organization Devices](actions/get-organization-devices.md) | read |  |

### Device Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get all Device Groups](actions/get-all-device-groups.md) | read |  |
| [Get Device Group](actions/get-device-group.md) | read |  |

### Device Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get all Device Types](actions/get-all-device-types.md) | read |  |
| [Get Device Type](actions/get-device-type.md) | read |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get all Events](actions/get-all-events.md) | read |  |
| [Get Event](actions/get-event.md) | read |  |

### Event Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Log](actions/get-event-log.md) | read |  |
| [Get Event Logs](actions/get-event-logs.md) | read |  |

### Last Value

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device Last Values](actions/get-device-last-values.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get all Organizations](actions/get-all-organizations.md) | read |  |
| [Get Organization](actions/get-organization.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get all Users](actions/get-all-users.md) | read |  |
| [Get User](actions/get-user.md) | read |  |

### Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Get all Variables](actions/get-all-variables.md) | read |  |
| [Get Device Variable](actions/get-device-variable.md) | read |  |
| [Get Device Variables](actions/get-device-variables.md) | read |  |
| [Get Variable](actions/get-variable.md) | read |  |

