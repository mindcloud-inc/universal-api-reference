# Doctly: Run Extractor



```
POST https://connect.mindcloud.co/v2/universal/apps/doctly/actions/run-extractor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Doctly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/doctly/actions/run-extractor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "invoice-extractor",
    "file": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/doctly/actions/run-extractor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "invoice-extractor",
      "file": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes | Extractor slug to execute, such as invoice-extractor. Example: `invoice-extractor`. |
| `file` | file | yes | Document file to process. Provide either file or URL. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `callbackUrl` | string | no | HTTPS webhook URL to notify when extraction completes. Example: `https://example.com/webhooks/doctly`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Doctly API returns.

## Native endpoint

Through the native Doctly API, this operation is `POST /e/:slug` (base URL `https://api.doctly.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-extractor.md) for the provider-specific parameters and requirements.

