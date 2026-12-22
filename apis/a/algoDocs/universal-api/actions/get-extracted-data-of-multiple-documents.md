# AlgoDocs: Get Extracted Data of Multiple Documents

Retrieves extracted data from AlgoDocs documents by extractor.

```
POST https://connect.mindcloud.co/v2/universal/apps/algoDocs/actions/get-extracted-data-of-multiple-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AlgoDocs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algoDocs/actions/get-extracted-data-of-multiple-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "extractorId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/algoDocs/actions/get-extracted-data-of-multiple-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "extractorId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `extractorId` | string | yes | The extractor ID from your AlgoDocs account. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `folderId` | string | no | Optional folder filter for extracted data results. |
| `date` | string | no | Optional ISO 8601 date filter for documents uploaded after this date. Example: `2017-06-21T10:45:52`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "documentId": 1,
      "fileName": "Ava Chen",
      "folderId": "string",
      "id": "string",
      "mediaExcel": "string",
      "mediaJson": "string",
      "mediaOriginal": "string",
      "mediaXml": "string",
      "pageNumber": 1,
      "processedAt": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "totalPages": 1,
      "uploadedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `documentId` | number |  |
| `fileName` | string |  |
| `folderId` | string |  |
| `id` | string |  |
| `mediaExcel` | string |  |
| `mediaJson` | string |  |
| `mediaOriginal` | string |  |
| `mediaXml` | string |  |
| `pageNumber` | number |  |
| `processedAt` | date |  |
| `status` | string |  |
| `totalPages` | number |  |
| `uploadedAt` | date |  |

## Native endpoint

Through the native AlgoDocs API, this operation is `GET /extracted_data/:extractorId` (base URL `https://api.algodocs.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-extracted-data-of-multiple-documents.md) for the provider-specific parameters and requirements.

