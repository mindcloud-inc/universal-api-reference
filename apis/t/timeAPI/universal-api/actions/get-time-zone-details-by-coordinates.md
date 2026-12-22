# TimeAPI: Get Time Zone Details By Coordinates

Retrieves time zone details by coordinates from TimeAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeAPI/actions/get-time-zone-details-by-coordinates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TimeAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeAPI/actions/get-time-zone-details-by-coordinates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "latitude": "52.3667",
    "longitude": "4.8945"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeAPI/actions/get-time-zone-details-by-coordinates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "latitude": "52.3667",
      "longitude": "4.8945"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `latitude` | number | yes | Latitude for timezone lookup. Example: `52.3667`. |
| `longitude` | number | yes | Longitude for timezone lookup. Example: `4.8945`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "current_utc_offset_seconds": 1,
      "day_of_week": "string",
      "dst_active": true,
      "dst_from": "2026-05-07T12:00:00.000Z",
      "dst_offset_seconds": 1,
      "dst_until": "2026-05-07T12:00:00.000Z",
      "dst_utc_offset_seconds": 1,
      "has_dst": true,
      "local_time": "2026-05-07T12:00:00.000Z",
      "standard_utc_offset_seconds": 1,
      "timezone": "string",
      "unix_timestamp": 1,
      "utc_time": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `current_utc_offset_seconds` | number | Current UTC offset in seconds. |
| `day_of_week` | string | Current local day of week. |
| `dst_active` | boolean | Whether daylight saving time is currently active. |
| `dst_from` | date | DST start instant. |
| `dst_offset_seconds` | number | DST offset in seconds. |
| `dst_until` | date | DST end instant. |
| `dst_utc_offset_seconds` | number | Daylight saving UTC offset in seconds. |
| `has_dst` | boolean | Whether the timezone observes daylight saving time. |
| `local_time` | date | Current local time. |
| `standard_utc_offset_seconds` | number | Standard UTC offset in seconds. |
| `timezone` | string | Resolved IANA timezone name. |
| `unix_timestamp` | number | Current Unix timestamp in seconds. |
| `utc_time` | date | Current UTC time. |

## Native endpoint

Through the native TimeAPI API, this operation is `GET /api/v1/timezone/coordinate` (base URL `https://www.timeapi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-time-zone-details-by-coordinates.md) for the provider-specific parameters and requirements.

