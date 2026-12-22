# AlgoDocs: Get Extracted Data of a Single Document

Retrieves extracted data from one AlgoDocs document.

```
POST https://connect.mindcloud.co/v2/universal/apps/algoDocs/actions/get-extracted-data-of-a-single-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AlgoDocs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algoDocs/actions/get-extracted-data-of-a-single-document/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/algoDocs/actions/get-extracted-data-of-a-single-document/run', {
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
| `documentId` | string | yes | The document ID returned by an AlgoDocs upload action. |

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

Through the native AlgoDocs API, this operation is `GET /extracted_data/:documentId` (base URL `https://api.algodocs.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-extracted-data-of-a-single-document.md) for the provider-specific parameters and requirements.

