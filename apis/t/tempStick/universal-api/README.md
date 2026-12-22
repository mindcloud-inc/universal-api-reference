# <img src="https://images.mindcloud.co/apps/icons/temp-stick_1776452327120.png" alt="Temp Stick logo" width="28" height="28"> Temp Stick: Universal API

Monitor Temp Stick sensors, alerts, reports, and user settings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tempStick/latest
- **Category:** IT Operations / Observability
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tempstick.com/
- **Vendor API docs:** https://tempstickapi.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tempStick/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert](actions/get-alert.md) | read | Retrieves a specific alert from Temp Stick. |
| [List Alerts](actions/list-alerts.md) | read | Retrieves all alerts in Temp Stick. |

### Email Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Reports](actions/get-email-reports.md) | read | Retrieves Temp Stick email report settings and downloadable reports. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List Sensor Notifications](actions/list-sensor-notifications.md) | read | Retrieves the last seven days of notifications for a Temp Stick sensor. |
| [List User Notifications](actions/list-user-notifications.md) | read | Retrieves the last seven days of Temp Stick user notifications. |

### Sensor

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sensor](actions/get-sensor.md) | read | Retrieves settings for a specific Temp Stick sensor. |
| [List Sensors](actions/list-sensors.md) | read | Retrieves all sensors assigned to the Temp Stick account. |
| [Update Sensor Settings](actions/update-sensor-settings.md) | update | Updates settings for an existing Temp Stick sensor. |

### Sensor Reading

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sensor Readings](actions/get-sensor-readings.md) | read | Retrieves readings for a Temp Stick sensor over a selected period. |

### Timezone

| Action | Operation | Description |
| --- | --- | --- |
| [List Timezones](actions/list-timezones.md) | read | Retrieves the list of supported Temp Stick timezones. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current Temp Stick user details. |
| [Update User Display Preferences](actions/update-user-display-preferences.md) | update | Updates Temp Stick display preferences for the current user. |

