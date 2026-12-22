# Final Space: List Characters



```
POST https://connect.mindcloud.co/v2/universal/apps/finalSpace/actions/list-characters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Final Space `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finalSpace/actions/list-characters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finalSpace/actions/list-characters/run', {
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
      "": [
        {
          "abilities": [
            "string"
          ],
          "alias": [
            "string"
          ],
          "gender": "string",
          "id": 1,
          "img_url": "https://example.com",
          "name": "Ava Chen",
          "origin": "string",
          "species": "string",
          "status": "string"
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
| `[]` | array<object> |  |
| `[].abilities` | array<string> |  |
| `[].alias` | array<string> |  |
| `[].gender` | string |  |
| `[].id` | number |  |
| `[].img_url` | string |  |
| `[].name` | string |  |
| `[].origin` | string |  |
| `[].species` | string |  |
| `[].status` | string |  |

## Native endpoint

Through the native Final Space API, this operation is `GET /character` (base URL `https://finalspaceapi.com/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-characters.md) for the provider-specific parameters and requirements.

