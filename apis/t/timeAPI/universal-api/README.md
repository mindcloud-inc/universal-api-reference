# <img src="https://images.mindcloud.co/apps/icons/time-api_1777993522164.png" alt="TimeAPI logo" width="28" height="28"> TimeAPI: Universal API

TimeAPI provides public REST endpoints for current time, Unix timestamps, and IANA timezone lookup data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/timeAPI/latest
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.timeapi.io
- **Vendor API docs:** https://www.timeapi.io/swagger/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current UTC Time](actions/get-current-utc-time.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeAPI/actions/get-current-utc-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Current Time By Coordinates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Time By Coordinates](actions/get-current-time-by-coordinates.md) | read | Retrieves the current time by coordinates from TimeAPI. |

### Current Time By Ip Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Time By IP Address](actions/get-current-time-by-ip-address.md) | read | Retrieves the current time by IP address from TimeAPI. |

### Current Time By Time Zone

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Time By Time Zone](actions/get-current-time-by-time-zone.md) | read | Retrieves the current time for an IANA time zone from TimeAPI. |

### Time Zone

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Time Zones](actions/list-available-time-zones.md) | read | Retrieves available IANA time zones from TimeAPI. |

### Time Zone Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Zone Details](actions/get-time-zone-details.md) | read | Retrieves time zone details by IANA name from TimeAPI. |

### Time Zone Details By Coordinates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Zone Details By Coordinates](actions/get-time-zone-details-by-coordinates.md) | read | Retrieves time zone details by coordinates from TimeAPI. |

### Unix Timestamp

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Unix Timestamp](actions/get-current-unix-timestamp.md) | read | Retrieves the current Unix timestamp from TimeAPI. |

### Unix Timestamp Microseconds

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Unix Timestamp Microseconds](actions/get-current-unix-timestamp-microseconds.md) | read | Retrieves the current Unix timestamp in microseconds from TimeAPI. |

### Unix Timestamp Milliseconds

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Unix Timestamp Milliseconds](actions/get-current-unix-timestamp-milliseconds.md) | read | Retrieves the current Unix timestamp in milliseconds from TimeAPI. |

### Unix Timestamp Nanoseconds

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Unix Timestamp Nanoseconds](actions/get-current-unix-timestamp-nanoseconds.md) | read | Retrieves the current Unix timestamp in nanoseconds from TimeAPI. |

### Utc Time

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current UTC Time](actions/get-current-utc-time.md) | read | Retrieves the current UTC time from TimeAPI. |

