# Storm Glass: Get Astronomy

Retrieves astronomy data from Storm Glass.

```
POST https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-astronomy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storm Glass `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-astronomy/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-astronomy/run', {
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
| `lat` | number | yes | Latitude of the desired coordinate in decimal degrees. Default: `37.7749`. |
| `lng` | number | yes | Longitude of the desired coordinate in decimal degrees. Default: `-122.4194`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | string | no | Optional UTC start timestamp as UNIX time or URL-encoded ISO time. |
| `end` | string | no | Optional UTC end date or timestamp. Storm Glass returns astronomy data for up to 10 days. |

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
| `data` | array<object> | Daily astronomy records for the requested coordinate. |
| `meta` | object | Request metadata and quota details. |

## Native endpoint

Through the native Storm Glass API, this operation is `GET /astronomy/point` (base URL `https://api.stormglass.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-astronomy.md) for the provider-specific parameters and requirements.

