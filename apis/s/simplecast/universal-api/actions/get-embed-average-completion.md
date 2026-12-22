# Simplecast: Get Embed Average Completion

Retrieves embed average completion analytics from Simplecast.

```
POST https://connect.mindcloud.co/v2/universal/apps/simplecast/actions/get-embed-average-completion/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simplecast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simplecast/actions/get-embed-average-completion/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simplecast/actions/get-embed-average-completion/run', {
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
      "collection": [
        {}
      ],
      "count": 1,
      "data": {},
      "description": "string",
      "href": "string",
      "id": "string",
      "name": "Ava Chen",
      "status": "string",
      "title": "string",
      "total": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `collection` | array<object> |  |
| `count` | number |  |
| `data` | object |  |
| `description` | string |  |
| `href` | string |  |
| `id` | string |  |
| `name` | string |  |
| `status` | string |  |
| `title` | string |  |
| `total` | number |  |
| `url` | string |  |

## Native endpoint

Through the native Simplecast API, this operation is `GET /analytics/embed/avg_completion` (base URL `https://api.simplecast.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-embed-average-completion.md) for the provider-specific parameters and requirements.

