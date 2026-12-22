# Evalumo: List Exported Projects

Retrieves exported project records from your Evalumo account.

```
POST https://connect.mindcloud.co/v2/universal/apps/evalumo/actions/list-exported-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evalumo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evalumo/actions/list-exported-projects/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evalumo/actions/list-exported-projects/run', {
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
| `lineItemsToExpand` | string | no | Optional comma-separated line item sections to expand, for example TasksByItem or Takeoff. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Evalumo API returns.

## Native endpoint

Through the native Evalumo API, this operation is `GET /exportedProject` (base URL `https://api.evalumo.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-exported-projects.md) for the provider-specific parameters and requirements.

