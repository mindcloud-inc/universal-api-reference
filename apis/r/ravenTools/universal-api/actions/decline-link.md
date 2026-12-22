# Raven Tools: Decline Link

Updates a link to declined in Raven Tools.

```
POST https://connect.mindcloud.co/v2/universal/apps/ravenTools/actions/decline-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Raven Tools `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ravenTools/actions/decline-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "link": "JSON array with one Raven link record including link id and status set to declined."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ravenTools/actions/decline-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "link": "JSON array with one Raven link record including link id and status set to declined."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `link` | string | yes | Default: `[{"status":"declined","link id":"31311500"}]`. Example: `JSON array with one Raven link record including link id and status set to declined.`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Raven Tools API returns.

## Native endpoint

Through the native Raven Tools API, this operation is `GET /api` (base URL `https://api.raventools.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/decline-link.md) for the provider-specific parameters and requirements.

