# Jooto: List Public Board Lists

Retrieves lists from a public Jooto project board.

```
POST https://connect.mindcloud.co/v2/universal/apps/jooto/actions/list-public-board-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jooto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jooto/actions/list-public-board-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jooto/actions/list-public-board-lists/run', {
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
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Unique identifier for the board list. |

## Native endpoint

Through the native Jooto API, this operation is `GET /api/public/v1/boards/:board_id/lists` (base URL `https://app.jooto.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-public-board-lists.md) for the provider-specific parameters and requirements.

