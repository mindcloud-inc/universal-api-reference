# Raindrop: Get Child Collections



```
POST https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/get-child-collections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Raindrop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/get-child-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/get-child-collections/run', {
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
      "items": [
        {
          "_id": 1,
          "count": 1,
          "cover": [
            "string"
          ],
          "created": "string",
          "expanded": true,
          "lastUpdate": "string",
          "public": true,
          "sort": 1,
          "title": "string",
          "view": "string"
        }
      ],
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> |  |
| `items[]._id` | number |  |
| `items[].count` | number |  |
| `items[].cover` | array<string> |  |
| `items[].created` | string |  |
| `items[].expanded` | boolean |  |
| `items[].lastUpdate` | string |  |
| `items[].public` | boolean |  |
| `items[].sort` | number |  |
| `items[].title` | string |  |
| `items[].view` | string |  |
| `result` | boolean |  |

## Native endpoint

Through the native Raindrop API, this operation is `GET /collections/childrens` (base URL `https://api.raindrop.io/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-child-collections.md) for the provider-specific parameters and requirements.

