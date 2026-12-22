# KnowledgeOwl: List Readers



```
POST https://connect.mindcloud.co/v2/universal/apps/knowledgeOwl/actions/list-readers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KnowledgeOwl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/knowledgeOwl/actions/list-readers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/knowledgeOwl/actions/list-readers/run', {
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
      "data": [
        [
          {}
        ]
      ],
      "valid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | array<object> |  |
| `data[].first_name` | string |  |
| `data[].id` | string |  |
| `data[].last_name` | string |  |
| `data[].projects[]` | array |  |
| `data[].status` | string |  |
| `data[].type` | string |  |
| `data[].username` | string |  |
| `valid` | boolean |  |

## Native endpoint

Through the native KnowledgeOwl API, this operation is `GET /reader.json` (base URL `https://app.knowledgeowl.com/api/head`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-readers.md) for the provider-specific parameters and requirements.

