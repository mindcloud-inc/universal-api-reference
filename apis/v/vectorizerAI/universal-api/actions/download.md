# Vectorizer AI: Download



```
POST https://connect.mindcloud.co/v2/universal/apps/vectorizerAI/actions/download/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vectorizer AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vectorizerAI/actions/download/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vectorizerAI/actions/download/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `image.token` | string | no |  |
| `output.file_format` | list | no | One of: `dxf`, `eps`, `pdf`, `png`, `svg`. Default: `svg`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `receipt` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Vectorizer AI API returns.

## Native endpoint

Through the native Vectorizer AI API, this operation is `POST /download` (base URL `https://api.vectorizer.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download.md) for the provider-specific parameters and requirements.

