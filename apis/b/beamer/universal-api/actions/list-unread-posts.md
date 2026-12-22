# Beamer: List Unread Posts

Retrieves unread posts from Beamer.

```
POST https://connect.mindcloud.co/v2/universal/apps/beamer/actions/list-unread-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beamer `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beamer/actions/list-unread-posts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beamer/actions/list-unread-posts/run', {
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
| `filter` | string | no |  |
| `forceFilter` | string | no |  |
| `filterUrl` | string | no |  |
| `dateFrom` | string | no |  |
| `language` | string | no |  |
| `category` | string | no |  |
| `userFirstName` | string | no |  |
| `userLastName` | string | no |  |
| `userEmail` | string | no |  |
| `userId` | string | no |  |
| `traceableLinks` | boolean | no |  |
| `ignoreRequestDetails` | boolean | no |  |
| `saveViews` | boolean | no |  |
| `markAsRead` | boolean | no |  |
| `ignoreFilters` | boolean | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Beamer API returns.

## Native endpoint

Through the native Beamer API, this operation is `GET /v0/unread` (base URL `https://api.getbeamer.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-unread-posts.md) for the provider-specific parameters and requirements.

