# Apple Map Links: Legacy Coordinate Map Link

Shows an Apple Maps coordinate using the legacy map link.

```
POST https://connect.mindcloud.co/v2/universal/apps/appleMapLinks/actions/legacy-coordinate-map-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apple Map Links `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appleMapLinks/actions/legacy-coordinate-map-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ll": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appleMapLinks/actions/legacy-coordinate-map-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ll": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ll` | string | yes | Legacy center coordinate as latitude,longitude. |
| `q` | string | no | Optional label for the specified coordinate or address. |
| `z` | number | no | Legacy zoom level. |
| `t` | string | no | Legacy map type: m standard, k satellite, h hybrid, r transit. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `url` | string | Generated Apple Maps URL. |

## Native endpoint

Through the native Apple Map Links API, this operation is `GET /` (base URL `https://maps.apple.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/legacy-coordinate-map-link.md) for the provider-specific parameters and requirements.

