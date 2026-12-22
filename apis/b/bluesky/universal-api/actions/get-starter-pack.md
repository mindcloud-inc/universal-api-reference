# Bluesky: Get Starter Pack

Retrieves details for a specific Bluesky starter pack.

```
POST https://connect.mindcloud.co/v2/universal/apps/bluesky/actions/get-starter-pack/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bluesky `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bluesky/actions/get-starter-pack/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "starterPack": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bluesky/actions/get-starter-pack/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "starterPack": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `starterPack` | string | yes | AT-URI of the starter pack to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "starterPack": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `starterPack` | object |  |

## Native endpoint

Through the native Bluesky API, this operation is `GET /xrpc/app.bsky.graph.getStarterPack` (base URL `{{credentials.pdsUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-starter-pack.md) for the provider-specific parameters and requirements.

