# Nutrient Document Web Services: Redact Documents

Updates a document with redactions in Nutrient Document Web Services API.

```
POST https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentWebServicesAPI/actions/redact-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nutrient Document Web Services `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentWebServicesAPI/actions/redact-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "strategy": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentWebServicesAPI/actions/redact-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "strategy": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | no | Public PDF URL to redact. |
| `file` | file | no | PDF file to redact. |
| `strategy` | string | yes | Redaction strategy to apply. |
| `strategyOptions` | object | no | Strategy-specific configuration. |
| `redactionState` | string | no | Whether to stage or apply the redactions. |
| `content[]` | array<object> | no | Specific content targets to redact. |
| `password` | string | no | Password for protected PDF files. |
| `data` | object | no | Multipart request metadata. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Nutrient Document Web Services API returns.

## Native endpoint

Through the native Nutrient Document Web Services API, this operation is `POST /processor/redact` (base URL `https://api.nutrient.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/redact-documents.md) for the provider-specific parameters and requirements.

