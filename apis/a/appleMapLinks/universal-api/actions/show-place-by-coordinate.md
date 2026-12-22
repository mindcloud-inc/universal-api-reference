# Apple Map Links: Show Place By Coordinate

Shows an Apple Maps place card by coordinate.

```
POST https://connect.mindcloud.co/v2/universal/apps/appleMapLinks/actions/show-place-by-coordinate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Apple Map Links `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appleMapLinks/actions/show-place-by-coordinate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "coordinate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appleMapLinks/actions/show-place-by-coordinate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "coordinate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `coordinate` | string | yes | Place location as a comma-separated latitude,longitude coordinate pair. |
| `name` | string | no | Optional custom name to display on the place card. |
| `map` | string | no | Optional map type: explore, driving, transit, satellite, or hybrid. |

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

Through the native Apple Map Links API, this operation is `GET /place` (base URL `https://maps.apple.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/show-place-by-coordinate.md) for the provider-specific parameters and requirements.

