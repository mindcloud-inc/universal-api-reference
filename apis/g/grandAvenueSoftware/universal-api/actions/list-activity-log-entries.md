# Grand Avenue Software: List Activity Log Entries

Retrieves activity log entries from Grand Avenue Software.

```
POST https://connect.mindcloud.co/v2/universal/apps/grandAvenueSoftware/actions/list-activity-log-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grand Avenue Software `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grandAvenueSoftware/actions/list-activity-log-entries/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grandAvenueSoftware/actions/list-activity-log-entries/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | e.g. `UpdatedTimestamp > 2025-12-18T00:00:00.000Z` |
| `select` | list<string> | no | Accepts multiple values in one string. |
| `expand` | list<string> | no | Accepts multiple values in one string. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `count` | boolean | no | Use count to return the total number of results. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Grand Avenue Software API returns.

## Native endpoint

Through the native Grand Avenue Software API, this operation is `GET /ActivityLogEntries` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-activity-log-entries.md) for the provider-specific parameters and requirements.

