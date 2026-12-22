# AWeber: Find Subscribers For List

Finds subscribers in an AWeber list.

```
POST https://connect.mindcloud.co/v2/universal/apps/aWeber/actions/find-subscribers-for-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AWeber `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aWeber/actions/find-subscribers-for-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "listId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aWeber/actions/find-subscribers-for-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string",
      "listId": "string"
    },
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
| `accountId` | string | yes |  |
| `email` | string | no |  |
| `listId` | string | yes |  |
| `name` | string | no |  |
| `status` | string | no |  |
| `tags` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AWeber API returns.

## Native endpoint

Through the native AWeber API, this operation is `GET /accounts/:accountId/lists/:listId/subscribers` (base URL `https://api.aweber.com/1.0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/find-subscribers-for-list.md) for the provider-specific parameters and requirements.

