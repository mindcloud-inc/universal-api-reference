# CAMB.AI: Fetch Bulk Sound and Music Results

Retrieves multiple sound and music results from CAMB.AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/cAMBAI/actions/fetch-bulk-sound-and-music-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CAMB.AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cAMBAI/actions/fetch-bulk-sound-and-music-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "runIds[]": [
      1
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cAMBAI/actions/fetch-bulk-sound-and-music-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "runIds[]": [1]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `runIds[]` | array<number> | yes | Two to five completed sound and music run identifiers. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native CAMB.AI API returns.

## Native endpoint

Through the native CAMB.AI API, this operation is `POST /text-to-sound-results` (base URL `https://client.camb.ai/apis`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-bulk-sound-and-music-results.md) for the provider-specific parameters and requirements.

