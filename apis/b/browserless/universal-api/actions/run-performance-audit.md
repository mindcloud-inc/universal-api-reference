# Browserless: Run Performance Audit

Retrieves Lighthouse audit results from Browserless.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserless/actions/run-performance-audit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Browserless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserless/actions/run-performance-audit/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserless/actions/run-performance-audit/run', {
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
| `url` | string | yes | The URL to analyze with Lighthouse. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | object | no | Optional Lighthouse configuration object passed through to Browserless for audit scoping and settings overrides. |
| `budgets[]` | array<object> | no | Optional Lighthouse budgets array used to evaluate resource and timing budgets during the audit. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Top-level Lighthouse audit payload returned by Browserless for the requested page. |
| `success` | boolean | Whether Browserless completed the Lighthouse performance audit successfully. |

## Native endpoint

Through the native Browserless API, this operation is `POST /performance` (base URL `https://production-sfo.browserless.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-performance-audit.md) for the provider-specific parameters and requirements.

