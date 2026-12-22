# Invoice.xhub: Auto-Detect and Parse Invoice



```
POST https://connect.mindcloud.co/v2/universal/apps/invoicexhub/actions/auto-detect-and-parse-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invoice.xhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invoicexhub/actions/auto-detect-and-parse-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data": "JVBERi0xLjQKJUZha2VQREY="
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invoicexhub/actions/auto-detect-and-parse-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data": "JVBERi0xLjQKJUZha2VQREY="
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data` | string | yes | Base64-encoded invoice document content. Default: `JVBERi0xLjQKJUZha2VQREY=`. |
| `filename` | string | no | Optional filename used to hint format detection. Default: `sample.pdf`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "detection": {},
      "errors": [
        {}
      ],
      "hash": "string",
      "invoice": {},
      "success": true,
      "warnings": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `detection` | object |  |
| `errors` | array<object> |  |
| `hash` | string |  |
| `invoice` | object |  |
| `success` | boolean |  |
| `warnings` | array<object> |  |

## Native endpoint

Through the native Invoice.xhub API, this operation is `POST /api/v1/invoice/parse` (base URL `https://service.invoice-api.xhub.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/auto-detect-and-parse-invoice.md) for the provider-specific parameters and requirements.

