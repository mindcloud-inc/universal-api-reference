# <img src="https://images.mindcloud.co/apps/icons/rachio-smart-hose-timer_1776367987510.png" alt="Rachio Smart Hose Timer logo" width="28" height="28"> Rachio Smart Hose Timer: Universal API

Manage smart hose timers, valves, schedules, and watering events

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rachioSmartHoseTimer/latest
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rachio.com/products/smart-hose-timer/
- **Vendor API docs:** https://rachio.readme.io/reference/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Person Info](actions/get-current-person-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rachioSmartHoseTimer/actions/get-current-person-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Controller Device](actions/get-controller-device.md) | read | Retrieves controller device details from Rachio. |
| [List Base Stations](actions/list-base-stations.md) | read | Retrieves smart hose timer base stations from Rachio. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Device Events](actions/list-device-events.md) | read | Retrieves device event records from Rachio. |
| [List Notification Webhook Event Types](actions/list-notification-webhook-event-types.md) | read | Retrieves notification webhook event types from Rachio. |
| [List Webhook Event Types](actions/list-webhook-event-types.md) | read | Retrieves webhook event types from Rachio. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Find Property By Entity](actions/find-property-by-entity.md) | read | Finds a property in Rachio by entity ID. |
| [Get Property](actions/get-property.md) | read | Retrieves property details from your Rachio account. |
| [List Properties](actions/list-properties.md) | read | Retrieves property records from your Rachio account. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Person Info](actions/get-current-person-info.md) | read | Retrieves the current person identifier from Rachio. |

### Programs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Planned Run Skip Overrides](actions/create-planned-run-skip-overrides.md) | create | Creates planned run skip overrides in Rachio. |
| [Create Program V2](actions/create-program-v2.md) | create | Creates a new program in Rachio. |
| [Create Skip Overrides](actions/create-skip-overrides.md) | create | Creates program skip overrides in Rachio. |
| [List Programs V2](actions/list-programs-v2.md) | read | Retrieves program records from your Rachio account. |
| [Update Program V2](actions/update-program-v2.md) | update | Updates an existing program in Rachio. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device Forecast](actions/get-device-forecast.md) | read | Retrieves a device forecast from Rachio. |
| [Get Valve Day Views](actions/get-valve-day-views.md) | read | Retrieves valve day views from Rachio. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Schedule](actions/get-current-schedule.md) | read | Retrieves the current schedule from Rachio. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person](actions/get-person.md) | read | Retrieves person details from your Rachio account. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Notification Webhook](actions/create-notification-webhook.md) | create | Creates a notification webhook for a Rachio device. |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Rachio. |
| [Delete Notification Webhook](actions/delete-notification-webhook.md) | delete | Deletes an existing notification webhook from Rachio. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Rachio. |
| [Get Notification Webhook](actions/get-notification-webhook.md) | read | Retrieves a notification webhook from Rachio. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a configured webhook from Rachio. |
| [List Device Webhooks](actions/list-device-webhooks.md) | read | Retrieves webhooks for a specific Rachio device. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves configured webhooks from your Rachio account. |
| [Update Notification Webhook](actions/update-notification-webhook.md) | update | Updates an existing notification webhook in Rachio. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Rachio. |

