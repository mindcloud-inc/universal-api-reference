# Cloudflare Browser Run: Get JSON

Retrieves structured JSON from Cloudflare Browser Run.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudflareBrowserRun/actions/get-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudflare Browser Run `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudflareBrowserRun/actions/get-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudflareBrowserRun/actions/get-json/run', {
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
| `html` | string | no | HTML content to render. Either HTML or URL must be set. |
| `url` | string | no | URL to navigate to. Either URL or HTML must be set. |
| `prompt` | string | no | Prompt to use for JSON extraction. Pass prompt or response format fields as documented. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `responseFormat` | object | no | Workers AI JSON-mode response format object with type and optional json_schema. |
| `customAi[]` | array<object> | no | Optional ordered list of custom AI model configurations for JSON extraction. |
| `cacheTTL` | number | no | Cache TTL in seconds. Set 0 to disable cache. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Cloudflare Browser Run API returns.

## Native endpoint

Through the native Cloudflare Browser Run API, this operation is `POST /accounts/:accountId/browser-rendering/json` (base URL `https://api.cloudflare.com/client/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-json.md) for the provider-specific parameters and requirements.

