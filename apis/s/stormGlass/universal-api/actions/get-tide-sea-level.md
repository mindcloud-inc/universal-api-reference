# Storm Glass: Get Tide Sea Level

Retrieves tide sea-level data from Storm Glass.

```
POST https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-tide-sea-level/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storm Glass `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-tide-sea-level/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": "37.7749",
    "lng": "-122.4194"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-tide-sea-level/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lat": "37.7749",
      "lng": "-122.4194"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lat` | number | yes | Latitude of the desired tide coordinate in decimal degrees. Default: `37.7749`. |
| `lng` | number | yes | Longitude of the desired tide coordinate in decimal degrees. Default: `-122.4194`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | string | no | Optional UTC start timestamp as UNIX time or URL-encoded ISO time. |
| `end` | string | no | Optional UTC end timestamp as UNIX time or URL-encoded ISO time. |
| `datum` | string | no | Optional tide datum. Use MSL or MLLW. Default: `MSL`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Hourly tide sea-level records. |
| `meta` | object | Request metadata, quota, datum, and tide station details. |

## Native endpoint

Through the native Storm Glass API, this operation is `GET /tide/sea-level/point` (base URL `https://api.stormglass.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tide-sea-level.md) for the provider-specific parameters and requirements.

