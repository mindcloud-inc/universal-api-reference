# DocuPipe: List Documents

Retrieves documents from DocuPipe.

```
POST https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/list-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocuPipe `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/list-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/list-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataset` | string | no | The dataset to filter documents by |
| `excludePayload` | boolean | no | Whether to exclude the result payload from the response Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "classIds": [
        "string"
      ],
      "classified": true,
      "dataset": "string",
      "documentId": "string",
      "fileExtension": "string",
      "filename": "Ava Chen",
      "fileType": "string",
      "language": "string",
      "metadata": {},
      "numPages": 1,
      "originalFileExtension": "string",
      "parentDocumentId": "string",
      "parentDocumentPages": [
        1
      ],
      "result": {},
      "status": "string",
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `classIds` | array<string> | List of class IDs assigned to the document. If classified is False, this will be None. |
| `classified` | boolean | Whether the document has been classified. |
| `dataset` | string | Name of the dataset to which the document belongs. |
| `documentId` | string | Unique identifier of the document. |
| `fileExtension` | string | Extension of the document file. |
| `filename` | string | Name of the document file. |
| `fileType` | string | Type of the document file. |
| `language` | string | Dominant language of the document. |
| `metadata` | object | Metadata associated with the document. This is a user-defined dictionary that can have any properties. |
| `numPages` | number | Number of pages in the document. |
| `originalFileExtension` | string | extension of the originally uploaded file, before any conversion (e.g. html, docx). none if no conversion occurred. |
| `parentDocumentId` | string | Unique identifier of the parent document, if this document was created by splitting another document. |
| `parentDocumentPages` | array<number> | List of page numbers from the parent document that make up this document (zero indexed). |
| `result` | object | Result of the document analysis if completed. |
| `status` | string | Current status of the document processing (deprecated, will be removed in future versions). |
| `timestamp` | string | Timestamp of the document creation. |

## Native endpoint

Through the native DocuPipe API, this operation is `GET /documents` (base URL `https://app.docupipe.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-documents.md) for the provider-specific parameters and requirements.

