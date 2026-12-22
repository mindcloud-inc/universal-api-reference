# <img src="https://images.mindcloud.co/apps/icons/air-pinpoint_1775502804627.png" alt="AirPinpoint logo" width="28" height="28"> AirPinpoint: Universal API

Track AirTags and other Find My-enabled devices, view location history, manage geofences, test webhook delivery, and generate temporary share links with the AirPinpoint API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/airPinpoint/latest
- **Category:** Support / Field Service
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://airpinpoint.com
- **Vendor API docs:** https://airpinpoint.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Trackables](actions/list-trackables.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airPinpoint/actions/list-trackables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (11)

### Geofence

| Action | Operation | Description |
| --- | --- | --- |
| [Create Geofence](actions/create-geofence.md) | create | Creates a geofence for AirPinpoint trackables. |
| [Delete Geofence](actions/delete-geofence.md) | delete | Deletes an existing geofence from AirPinpoint. |
| [List Geofences](actions/list-geofences.md) | read | Retrieves configured geofences for AirPinpoint trackables. |
| [Update Geofence](actions/update-geofence.md) | update | Updates an existing geofence in AirPinpoint. |

### Share Link

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Share Link](actions/generate-share-link.md) | create | Creates a temporary share link for a trackable in AirPinpoint. |

### Trackable

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trackable](actions/get-trackable.md) | read | Retrieves details for a trackable in AirPinpoint. |
| [List Trackables](actions/list-trackables.md) | read | Retrieves trackable devices linked to AirPinpoint. |

### Trackable Battery

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trackable Battery](actions/get-trackable-battery.md) | read | Retrieves battery status for a trackable in AirPinpoint. |
| [Reset Trackable Battery](actions/reset-trackable-battery.md) | update | Resets the battery counter for a trackable in AirPinpoint. |

### Trackable Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trackable Locations](actions/get-trackable-locations.md) | read | Retrieves location data for a trackable in AirPinpoint. |

### Webhook Test

| Action | Operation | Description |
| --- | --- | --- |
| [Test Geofence Webhook](actions/test-geofence-webhook.md) | create | Sends a test geofence webhook from AirPinpoint. |

