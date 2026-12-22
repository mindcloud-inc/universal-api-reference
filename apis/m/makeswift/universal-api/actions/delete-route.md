# Makeswift: Delete Route



```
POST https://connect.mindcloud.co/v2/universal/apps/makeswift/actions/delete-route/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Makeswift `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/makeswift/actions/delete-route/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "routeIdOrPathname": "Ava Chen",
    "siteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/makeswift/actions/delete-route/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "routeIdOrPathname": "Ava Chen",
      "siteId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `routeIdOrPathname` | string | yes | Route ID or pathname to delete. |
| `siteId` | string | yes | The site ID containing the route. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Makeswift API returns.

## Native endpoint

Through the native Makeswift API, this operation is `DELETE /v2/routes/:routeIdOrPathname` (base URL `https://api.makeswift.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-route.md) for the provider-specific parameters and requirements.

