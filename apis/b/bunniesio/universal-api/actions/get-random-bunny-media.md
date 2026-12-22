# Bunnies.io: Get Random Bunny Media



```
POST https://connect.mindcloud.co/v2/universal/apps/bunniesio/actions/get-random-bunny-media/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bunnies.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bunniesio/actions/get-random-bunny-media/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "media": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bunniesio/actions/get-random-bunny-media/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "media": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `media` | list | yes | One requested native media format. The provider redirects to the raw media URL. One of: `0`, `1`, `2`, `3`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bunnies.io API returns.

## Native endpoint

Through the native Bunnies.io API, this operation is `GET /v2/loop/random/redirect/` (base URL `https://api.bunnies.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-bunny-media.md) for the provider-specific parameters and requirements.

