# <img src="https://images.mindcloud.co/apps/icons/thingsboard_1775840992370.png" alt="ThingsBoard logo" width="28" height="28"> ThingsBoard: Universal API

Manage IoT devices, assets, dashboards, telemetry, and alarms

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/thingsBoard/latest
- **Category:** IT Operations / Observability
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://thingsboard.io
- **Vendor API docs:** https://thingsboard.io/docs/paas/reference/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (27)

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Acknowledge Alarm](actions/acknowledge-alarm.md) | update | Acknowledges an alarm in ThingsBoard. |
| [Clear Alarm](actions/clear-alarm.md) | update | Clears an alarm in ThingsBoard. |
| [Get Alarm](actions/get-alarm.md) | read | Retrieves an alarm from ThingsBoard. |
| [List Alarm Types](actions/list-alarm-types.md) | read | Retrieves available alarm types from ThingsBoard. |
| [List Alarms](actions/list-alarms.md) | read | Retrieves alarms for a specific entity from ThingsBoard. |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Asset](actions/delete-asset.md) | delete | Deletes an asset from ThingsBoard. |
| [Get Asset](actions/get-asset.md) | read | Retrieves an asset from ThingsBoard. |
| [Get Asset Info](actions/get-asset-info.md) | read | Retrieves asset info from ThingsBoard. |
| [List Asset Infos](actions/list-asset-infos.md) | read | Retrieves asset info records from ThingsBoard. |
| [Save Asset](actions/save-asset.md) | update | Creates or updates an asset in ThingsBoard. |

### Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attributes](actions/get-attributes.md) | read | Retrieves attributes for a specific entity from ThingsBoard. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from ThingsBoard. |
| [Get Customer Info](actions/get-customer-info.md) | read | Retrieves customer info from ThingsBoard. |
| [List Customer Infos](actions/list-customer-infos.md) | read | Retrieves customer info records from ThingsBoard. |
| [Save Customer](actions/save-customer.md) | update | Creates or updates a customer in ThingsBoard. |

### Dashboards

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dashboard](actions/get-dashboard.md) | read | Retrieves a dashboard with configuration from ThingsBoard. |
| [List Dashboards](actions/list-dashboards.md) | read | Retrieves dashboard info records from ThingsBoard. |
| [Save Dashboard](actions/save-dashboard.md) | update | Creates or updates a dashboard in ThingsBoard. |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Device](actions/delete-device.md) | delete | Deletes a device from ThingsBoard. |
| [Get Device](actions/get-device.md) | read | Retrieves a device from ThingsBoard. |
| [List Device Infos](actions/list-device-infos.md) | read | Retrieves device info records from ThingsBoard. |
| [Save Device](actions/save-device.md) | update | Creates or updates a device in ThingsBoard. |

### Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Find Related Entities](actions/find-related-entities.md) | read | Finds entities related to a record in ThingsBoard. |

### Relation

| Action | Operation | Description |
| --- | --- | --- |
| [List Relation Infos](actions/list-relation-infos.md) | read |  |
| [Save Relation](actions/save-relation.md) | update |  |

### Time

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Series](actions/get-time-series.md) | read | Retrieves latest time series values from ThingsBoard. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from ThingsBoard. |

