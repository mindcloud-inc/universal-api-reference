# Easy Redmine: List Issues

Retrieves issues from Easy Redmine.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyRedmine/actions/list-issues/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easy Redmine `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyRedmine/actions/list-issues/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyRedmine/actions/list-issues/run', {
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
      "assignedTo": {},
      "createdOn": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": 1,
      "priority": {},
      "project": {},
      "status": {},
      "subject": "string",
      "updatedOn": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedTo` | object |  |
| `createdOn` | date |  |
| `description` | string |  |
| `id` | number |  |
| `priority` | object |  |
| `project` | object |  |
| `status` | object |  |
| `subject` | string |  |
| `updatedOn` | date |  |

## Native endpoint

Through the native Easy Redmine API, this operation is `GET /issues.json` (base URL `https://3f73561b8b.bigus-e5.easy8.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-issues.md) for the provider-specific parameters and requirements.

