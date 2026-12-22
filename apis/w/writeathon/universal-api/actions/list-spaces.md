# Writeathon: List Spaces

Retrieves the user's spaces from Writeathon.

```
POST https://connect.mindcloud.co/v2/universal/apps/writeathon/actions/list-spaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Writeathon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/writeathon/actions/list-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/writeathon/actions/list-spaces/run', {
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
        {
          "author": "string",
          "cover": "string",
          "created": "string",
          "description": "string",
          "emojiIcon": "string",
          "id": "string",
          "order": 1,
          "status": 1,
          "style": "string",
          "title": "string",
          "updated": "string"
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
| `data` | array<object> |  |
| `data[].author` | string |  |
| `data[].cover` | string |  |
| `data[].created` | string |  |
| `data[].description` | string |  |
| `data[].emojiIcon` | string |  |
| `data[].id` | string |  |
| `data[].order` | number |  |
| `data[].status` | number |  |
| `data[].style` | string |  |
| `data[].title` | string |  |
| `data[].updated` | string |  |

## Native endpoint

Through the native Writeathon API, this operation is `GET /v1/users/{{credentials.userId}}/spaces` (base URL `https://api.writeathon.cn`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-spaces.md) for the provider-specific parameters and requirements.

