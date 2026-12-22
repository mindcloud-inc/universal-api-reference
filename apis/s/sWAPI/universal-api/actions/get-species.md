# SWAPI: Get Species



```
POST https://connect.mindcloud.co/v2/universal/apps/sWAPI/actions/get-species/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SWAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sWAPI/actions/get-species/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sWAPI/actions/get-species/run', {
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
| `id` | number | yes | The numeric species identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "average_height": "string",
      "classification": "string",
      "designation": "string",
      "language": "string",
      "name": "Ava Chen",
      "skin_colors": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `average_height` | string |  |
| `classification` | string |  |
| `designation` | string |  |
| `language` | string |  |
| `name` | string |  |
| `skin_colors` | string |  |
| `url` | string |  |

## Native endpoint

Through the native SWAPI API, this operation is `GET /species/:id/` (base URL `https://swapi.dev/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-species.md) for the provider-specific parameters and requirements.

