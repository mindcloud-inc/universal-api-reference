# PrexView: Create document from JSON

Creates a document in PrexView from JSON data.

```
POST https://connect.mindcloud.co/v2/universal/apps/prexView/actions/create-document-from-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PrexView `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prexView/actions/create-document-from-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "json": "Paste JSON data",
    "template": "invoice-customer-{{Data.customer}}",
    "output": "pdf"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prexView/actions/create-document-from-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "json": "Paste JSON data",
      "template": "invoice-customer-{{Data.customer}}",
      "output": "pdf"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `json` | string | yes | JSON data to transform into the selected output format. Example: `Paste JSON data`. |
| `template` | string | yes | PrexView template name to use for document creation. Example: `invoice-customer-{{Data.customer}}`. |
| `output` | list<string> | yes | Document format to create: html, pdf, png, or jpg. One of: `HTML`, `JPG`, `PDF`, `PNG`. Default: `pdf`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateBackup` | string | no | Backup template name to use when the main template is unavailable. Example: `fallback-template`. |
| `note` | string | no | Optional metadata note for the transaction, up to 500 characters. Example: `Document: Invoice Customer: {{Data.customer}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "contentType": "string",
      "rateLimitLimit": 1,
      "rateLimitRemaining": 1,
      "rateLimitReset": 1,
      "transactionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Rendered document content returned by PrexView. |
| `contentType` | string | MIME type of the rendered document. |
| `rateLimitLimit` | number | Total transaction limit from X-RateLimit-Limit. |
| `rateLimitRemaining` | number | Remaining transactions from X-RateLimit-Remaining. |
| `rateLimitReset` | number | Unix timestamp when transaction quota resets. |
| `transactionId` | string | PrexView transaction ID from the x-transaction-id response header. |

## Native endpoint

Through the native PrexView API, this operation is `POST /v1/transform` (base URL `https://api.prexview.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-document-from-json.md) for the provider-specific parameters and requirements.

