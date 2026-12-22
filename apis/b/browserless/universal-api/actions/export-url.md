# Browserless: Export Url

Downloads a URL in its native format from Browserless.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserless/actions/export-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Browserless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserless/actions/export-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserless/actions/export-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | The URL to export in its native content type. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeResources` | boolean | no | Whether to return a ZIP archive with the page HTML and linked resources. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Browserless API returns.

## Native endpoint

Through the native Browserless API, this operation is `POST /export` (base URL `https://production-sfo.browserless.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-url.md) for the provider-specific parameters and requirements.

