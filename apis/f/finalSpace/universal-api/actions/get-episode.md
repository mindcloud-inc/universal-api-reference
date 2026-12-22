# Final Space: Get Episode



```
POST https://connect.mindcloud.co/v2/universal/apps/finalSpace/actions/get-episode/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Final Space `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finalSpace/actions/get-episode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finalSpace/actions/get-episode/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Numeric Episode ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "air_date": "string",
      "characters": [
        "string"
      ],
      "director": "string",
      "id": 1,
      "img_url": "https://example.com",
      "name": "Ava Chen",
      "writer": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `air_date` | string |  |
| `characters` | array<string> |  |
| `director` | string |  |
| `id` | number |  |
| `img_url` | string |  |
| `name` | string |  |
| `writer` | string |  |

## Native endpoint

Through the native Final Space API, this operation is `GET /episode/:id` (base URL `https://finalspaceapi.com/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-episode.md) for the provider-specific parameters and requirements.

