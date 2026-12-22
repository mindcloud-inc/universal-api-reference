# Koncile OCR: List Documents



```
POST https://connect.mindcloud.co/v2/universal/apps/koncileOCR/actions/list-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Koncile OCR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/koncileOCR/actions/list-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/koncileOCR/actions/list-documents/run', {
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
| `end_date` | string | no | Filter documents created on or before this YYYY-MM-DD date. |
| `start_date` | string | no | Filter documents created on or after this YYYY-MM-DD date. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "document_ids": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `document_ids` | array<number> | The document identifiers returned by Koncile. |

## Native endpoint

Through the native Koncile OCR API, this operation is `GET /fetch_documents` (base URL `https://api.koncile.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-documents.md) for the provider-specific parameters and requirements.

