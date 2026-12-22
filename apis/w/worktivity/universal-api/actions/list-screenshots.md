# Worktivity: List Screenshots

Retrieves screenshots from Worktivity with optional filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/worktivity/actions/list-screenshots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Worktivity `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worktivity/actions/list-screenshots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worktivity/actions/list-screenshots/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "createDate": "2026-05-07T12:00:00.000Z",
      "data": [
        1
      ],
      "employee": {},
      "filename": "Ava Chen",
      "id": "string",
      "project": {},
      "projectTask": {},
      "type": "string",
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createDate` | date |  |
| `data` | array<number> |  |
| `employee` | object |  |
| `filename` | string |  |
| `id` | string |  |
| `project` | object |  |
| `projectTask` | object |  |
| `type` | string |  |
| `user` | object |  |

## Native endpoint

Through the native Worktivity API, this operation is `POST /Screenshots/List` (base URL `https://open-api.useworktivity.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-screenshots.md) for the provider-specific parameters and requirements.

