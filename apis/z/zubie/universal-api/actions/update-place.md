# Zubie: Update Place

Updates an existing place in Zubie.

```
POST https://connect.mindcloud.co/v2/universal/apps/zubie/actions/update-place/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zubie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zubie/actions/update-place/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from_time": "string",
    "place_key": "string",
    "to_time": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zubie/actions/update-place/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from_time": "string",
      "place_key": "string",
      "to_time": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from_time` | string | yes | Start time window in hh:mm format. |
| `place_key` | string | yes | Unique place key. |
| `to_time` | string | yes | End time window in hh:mm format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "category": "string",
      "key": "string",
      "name": "Ava Chen",
      "radius": 1,
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `category` | string |  |
| `key` | string |  |
| `name` | string |  |
| `radius` | number |  |
| `updated` | string |  |

## Native endpoint

Through the native Zubie API, this operation is `POST /place/{place_key}` (base URL `https://api.zubiecar.com/api/v2/zinc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-place.md) for the provider-specific parameters and requirements.

