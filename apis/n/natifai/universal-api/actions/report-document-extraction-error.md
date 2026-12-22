# Natif.ai: Report Document Extraction Error

Creates an extraction error report for a document in Natif.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/natifai/actions/report-document-extraction-error/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Natif.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/natifai/actions/report-document-extraction-error/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/natifai/actions/report-document-extraction-error/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentId` | string | yes | UUID of the document. |
| `description` | string | no | Free-text description of the extraction error. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `incorrectFields[]` | array<object> | no | List of incorrect extraction fields, when known. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Created extraction error report ID. |

## Native endpoint

Through the native Natif.ai API, this operation is `POST /documents/[:documentId]/error-report/extraction` (base URL `https://api.natif.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/report-document-extraction-error.md) for the provider-specific parameters and requirements.

