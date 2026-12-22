# Natif.ai: Get Document

Retrieves a document and its processing status from Natif.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/natifai/actions/get-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Natif.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/natifai/actions/get-document/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/natifai/actions/get-document/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `getProcessInstance` | boolean | no | Return detailed processing information for workflow-processed documents. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "doc": "2026-05-07T12:00:00.000Z",
      "document_type": "string",
      "filename_origin": "Ava Chen",
      "language": "string",
      "num_pages": 1,
      "page_num": 1,
      "postprocessing_status": "string",
      "preview": true,
      "process_instance": {},
      "process_instance_id": "string",
      "processing_status": "string",
      "retrieved": true,
      "uploader_username": "Ava Chen",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `doc` | date | Deprecated document timestamp from the API. |
| `document_type` | string |  |
| `filename_origin` | string |  |
| `language` | string |  |
| `num_pages` | number |  |
| `page_num` | number | Deprecated page count field. |
| `postprocessing_status` | string |  |
| `preview` | boolean |  |
| `process_instance` | object |  |
| `process_instance_id` | string |  |
| `processing_status` | string |  |
| `retrieved` | boolean |  |
| `uploader_username` | string | Email of the uploader. |
| `uuid` | string | Unique document ID. |

## Native endpoint

Through the native Natif.ai API, this operation is `GET /documents/[:documentId]` (base URL `https://api.natif.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document.md) for the provider-specific parameters and requirements.

