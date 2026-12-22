# Final Space: List Quotes



```
POST https://connect.mindcloud.co/v2/universal/apps/finalSpace/actions/list-quotes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Final Space `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finalSpace/actions/list-quotes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finalSpace/actions/list-quotes/run', {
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
          "by": "string",
          "character": "string",
          "id": 1,
          "image": "string",
          "quote": "string"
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
| `[].by` | string |  |
| `[].character` | string |  |
| `[].id` | number |  |
| `[].image` | string |  |
| `[].quote` | string |  |

## Native endpoint

Through the native Final Space API, this operation is `GET /quote` (base URL `https://finalspaceapi.com/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-quotes.md) for the provider-specific parameters and requirements.

