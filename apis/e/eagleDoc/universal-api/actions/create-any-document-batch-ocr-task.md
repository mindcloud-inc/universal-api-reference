# Eagle Doc: Create Any Document Batch OCR Task

Creates an any-document batch OCR task in Eagle Doc.

```
POST https://connect.mindcloud.co/v2/universal/apps/eagleDoc/actions/create-any-document-batch-ocr-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eagle Doc `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eagleDoc/actions/create-any-document-batch-ocr-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eagleDoc/actions/create-any-document-batch-ocr-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `configId` | string | no | Optional Eagle Doc custom extraction configuration ID |
| `docType` | string | no | Known Eagle Doc document type for more stable batch extraction |
| `file` | file | yes | Archive file that contains the batch input files |
| `privacy` | boolean | no | Whether Eagle Doc should avoid storing the uploaded file |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdTime": "2026-05-07T12:00:00.000Z",
      "finishedTime": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "messages": {},
      "numberOfFiles": 1,
      "numberOfPages": 1,
      "originalFileNames": [
        "Ava Chen"
      ],
      "queryParams": {
        "configId": "string",
        "docType": "string",
        "endPoint": "string",
        "fromDashboardSaveResult": "string",
        "privacy": "string"
      },
      "status": "string",
      "taskType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdTime` | date |  |
| `finishedTime` | date |  |
| `id` | string |  |
| `messages` | object |  |
| `numberOfFiles` | number |  |
| `numberOfPages` | number |  |
| `originalFileNames[]` | string |  |
| `queryParams.configId` | string |  |
| `queryParams.docType` | string |  |
| `queryParams.endPoint` | string |  |
| `queryParams.fromDashboardSaveResult` | string |  |
| `queryParams.privacy` | string |  |
| `status` | string |  |
| `taskType` | string |  |

## Native endpoint

Through the native Eagle Doc API, this operation is `POST /api/anydoc/extract/batch/task/v1` (base URL `https://de.eagle-doc.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-any-document-batch-ocr-task.md) for the provider-specific parameters and requirements.

