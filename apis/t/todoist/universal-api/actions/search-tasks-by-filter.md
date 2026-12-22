# Todoist: Search Tasks By Filter

Finds tasks in Todoist by filter query.

```
POST https://connect.mindcloud.co/v2/universal/apps/todoist/actions/search-tasks-by-filter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Todoist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/todoist/actions/search-tasks-by-filter/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/todoist/actions/search-tasks-by-filter/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Filter query string |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nextCursor": "string",
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nextCursor` | string | Cursor for the next page when available |
| `results` | array<object> | Tasks matching the filter query |

## Native endpoint

Through the native Todoist API, this operation is `GET /api/v1/tasks/filter` (base URL `https://api.todoist.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-tasks-by-filter.md) for the provider-specific parameters and requirements.

