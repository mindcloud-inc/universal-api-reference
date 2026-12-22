# lc.cx: Update Tags in Bulk

Updates tags in bulk in lc.cx.

```
POST https://connect.mindcloud.co/v2/universal/apps/lccx/actions/update-tags-in-bulk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a lc.cx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lccx/actions/update-tags-in-bulk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tags[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lccx/actions/update-tags-in-bulk/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tags[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tags[]` | array<object> | yes | An array of tag objects to update, each with id, name, and optional color. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native lc.cx API returns.

## Native endpoint

Through the native lc.cx API, this operation is `POST /tags/update/bulk` (base URL `https://api.lc.cx/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-tags-in-bulk.md) for the provider-specific parameters and requirements.

