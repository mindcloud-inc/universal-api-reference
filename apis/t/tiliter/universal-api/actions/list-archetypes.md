# Tiliter: List Archetypes

Retrieves archetypes from the Tiliter Recognition API.

```
POST https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/list-archetypes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tiliter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/list-archetypes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/list-archetypes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "archetypes": [
        {
          "alternateNames": [
            "Ava Chen"
          ],
          "department": "string",
          "description": "string",
          "exampleImages": [
            "string"
          ],
          "feature1": "string",
          "feature2": "string",
          "id": "string",
          "keywords": [
            "string"
          ],
          "type": "string",
          "variety": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archetypes` | array<object> |  |
| `archetypes[].alternateNames` | array |  |
| `archetypes[].department` | string |  |
| `archetypes[].description` | string |  |
| `archetypes[].exampleImages` | array<string> |  |
| `archetypes[].exampleImages[]` | string |  |
| `archetypes[].feature1` | string |  |
| `archetypes[].feature2` | string |  |
| `archetypes[].id` | string |  |
| `archetypes[].keywords` | array |  |
| `archetypes[].type` | string |  |
| `archetypes[].variety` | string |  |

## Native endpoint

Through the native Tiliter API, this operation is `GET /archetypes/` (base URL `https://recognition.services.tiliter.com/v1/15`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-archetypes.md) for the provider-specific parameters and requirements.

