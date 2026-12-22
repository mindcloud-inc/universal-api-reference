# Freelo: List All Projects

Retrieves all accessible projects from Freelo.

```
POST https://connect.mindcloud.co/v2/universal/apps/freelo/actions/list-all-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freelo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freelo/actions/list-all-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freelo/actions/list-all-projects/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Freelo API returns.

## Native endpoint

Through the native Freelo API, this operation is `GET /all-projects` (base URL `https://api.freelo.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-projects.md) for the provider-specific parameters and requirements.

