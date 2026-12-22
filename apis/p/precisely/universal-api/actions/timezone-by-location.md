# Precisely: Timezone By Location

Retrieves time zone details from Precisely by location.

```
POST https://connect.mindcloud.co/v2/universal/apps/precisely/actions/timezone-by-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Precisely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/precisely/actions/timezone-by-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "latitude": 1,
    "longitude": 1,
    "timestamp": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/precisely/actions/timezone-by-location/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "latitude": 1,
      "longitude": 1,
      "timestamp": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `latitude` | number | yes | Latitude in decimal degrees. |
| `longitude` | number | yes | Longitude in decimal degrees. |
| `timestamp` | number | yes | Unix timestamp in milliseconds for the moment to evaluate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dstOffset": 1,
      "timestamp": 1,
      "timezoneName": "Ava Chen",
      "utcOffset": 1,
      "zoneType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dstOffset` | number | Daylight saving offset in milliseconds. |
| `timestamp` | number | Evaluated Unix timestamp in milliseconds. |
| `timezoneName` | string | Human-readable timezone name. |
| `utcOffset` | number | UTC offset in milliseconds. |
| `zoneType` | string | IANA timezone identifier. |

## Native endpoint

Through the native Precisely API, this operation is `GET /timezone/v1/timezone/bylocation` (base URL `https://api.precisely.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/timezone-by-location.md) for the provider-specific parameters and requirements.

