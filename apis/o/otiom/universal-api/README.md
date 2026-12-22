# <img src="https://images.mindcloud.co/apps/icons/otiom_1776452140866.png" alt="Otiom logo" width="28" height="28"> Otiom: Universal API

Otiom provides access to patients, alerts, geofences, devices, and related safety data for Otiom care workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/otiom/latest
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://otiom.com
- **Vendor API docs:** https://api.otiom.com/swagger/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Patients](actions/list-patients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/otiom/actions/list-patients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Alarm

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Alarms](actions/list-active-alarms.md) | read | Retrieves active alarms from Otiom. |
| [List Alarms](actions/list-alarms.md) | read | Retrieves alarms from Otiom. |

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active Alerts](actions/get-active-alerts.md) | read | Retrieves active alerts from Otiom. |

### Beacon

| Action | Operation | Description |
| --- | --- | --- |
| [List Beacons](actions/list-beacons.md) | read | Retrieves beacons from Otiom. |

### Companion

| Action | Operation | Description |
| --- | --- | --- |
| [List Companions](actions/list-companions.md) | read | Retrieves companions from Otiom. |

### Geofence

| Action | Operation | Description |
| --- | --- | --- |
| [Create Geofence](actions/create-geofence.md) | create | Creates a new geofence in Otiom. |
| [Get Geofence](actions/get-geofence.md) | read | Retrieves a geofence from Otiom. |
| [List Geofences](actions/list-geofences.md) | read | Retrieves geofences from Otiom. |

### Helper

| Action | Operation | Description |
| --- | --- | --- |
| [List Helpers](actions/list-helpers.md) | read | Retrieves helpers from Otiom. |

### Patient

| Action | Operation | Description |
| --- | --- | --- |
| [Create Patient](actions/create-patient.md) | create | Creates a new patient in Otiom. |
| [Get Patient](actions/get-patient.md) | read | Retrieves a patient from Otiom. |
| [List Patients](actions/list-patients.md) | read | Retrieves patients from Otiom. |

### Patient Alarm Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Patient Alarm Status](actions/get-patient-alarm-status.md) | read | Retrieves a patient's alarm status from Otiom. |

### Patient Helper

| Action | Operation | Description |
| --- | --- | --- |
| [List Patient Helpers](actions/list-patient-helpers.md) | read | Retrieves helpers for a patient from Otiom. |

### Patient Homebase

| Action | Operation | Description |
| --- | --- | --- |
| [Get Patient Homebase](actions/get-patient-homebase.md) | read | Retrieves a patient's homebase from Otiom. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Otiom. |

### Track

| Action | Operation | Description |
| --- | --- | --- |
| [List Tracks](actions/list-tracks.md) | read | Retrieves tracks from Otiom. |

