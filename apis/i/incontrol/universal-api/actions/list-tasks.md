# Incontrol: List Tasks

Retrieves a list of tasks from Incontrol.

```
POST https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/list-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Incontrol `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/list-tasks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/list-tasks/run', {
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
      "count": 1,
      "page": 1,
      "perPage": 1,
      "response": [
        {
          "dateTime": "2026-05-07T12:00:00.000Z",
          "document": {},
          "drafts": [
            {}
          ],
          "finished": "2026-05-07T12:00:00.000Z",
          "form": {},
          "id": "string",
          "name": "Ava Chen",
          "organization": {},
          "user": {}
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
| `count` | number |  |
| `page` | number |  |
| `perPage` | number |  |
| `response` | array<object> |  |
| `response[].dateTime` | date |  |
| `response[].document` | object |  |
| `response[].drafts` | array<object> |  |
| `response[].finished` | date |  |
| `response[].form` | object |  |
| `response[].id` | string |  |
| `response[].name` | string |  |
| `response[].organization` | object |  |
| `response[].user` | object |  |

## Native endpoint

Through the native Incontrol API, this operation is `GET /api/v1/task` (base URL `https://portal.incontrol.app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tasks.md) for the provider-specific parameters and requirements.

