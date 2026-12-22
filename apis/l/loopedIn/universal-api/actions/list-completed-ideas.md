# LoopedIn: List Completed Ideas

Retrieves completed ideas from LoopedIn.

```
POST https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/list-completed-ideas/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoopedIn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/list-completed-ideas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/list-completed-ideas/run', {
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
      "account": "string",
      "archived": true,
      "category": {},
      "completed": true,
      "created": "string",
      "createdBy": "string",
      "description": "string",
      "effort": 1,
      "followers": [
        {}
      ],
      "id": "string",
      "priority": 1,
      "public": true,
      "title": "string",
      "value": 1,
      "votes": 1,
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | string |  |
| `archived` | boolean |  |
| `category` | object |  |
| `completed` | boolean |  |
| `created` | string |  |
| `createdBy` | string |  |
| `description` | string |  |
| `effort` | number |  |
| `followers` | array<object> |  |
| `id` | string |  |
| `priority` | number |  |
| `public` | boolean |  |
| `title` | string |  |
| `value` | number |  |
| `votes` | number |  |
| `workspace` | string |  |

## Native endpoint

Through the native LoopedIn API, this operation is `GET /ideas` (base URL `https://api.loopedin.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-completed-ideas.md) for the provider-specific parameters and requirements.

