# Cataas: Get Random Cat Media With Text



```
POST https://connect.mindcloud.co/v2/universal/apps/cataas/actions/get-random-cat-media-with-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cataas `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cataas/actions/get-random-cat-media-with-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cataas/actions/get-random-cat-media-with-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | Text to render over the random cat image. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Cataas API returns.

## Native endpoint

Through the native Cataas API, this operation is `GET /cat/says/:text` (base URL `https://cataas.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-cat-media-with-text.md) for the provider-specific parameters and requirements.

