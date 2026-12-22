# Nagaris: List Client Groups

Finds client groups in Nagaris by filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/nagaris/actions/list-client-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nagaris `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nagaris/actions/list-client-groups/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nagaris/actions/list-client-groups/run', {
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
| `search` | string | no | Search across client group name and code fields. |
| `name` | string | no | Filter client groups by name contains. |
| `status` | list | no | Filter by client group status. One of: `0`, `1`, `2`, `3`. |
| `isFinalised` | boolean | no | Filter by whether the client group is finalised. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Nagaris API returns.

## Native endpoint

Through the native Nagaris API, this operation is `GET /client-groups/` (base URL `https://core.nagaris.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-client-groups.md) for the provider-specific parameters and requirements.

