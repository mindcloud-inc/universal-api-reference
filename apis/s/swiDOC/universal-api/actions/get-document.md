# swiDOC: Get Document

Retrieves a document from swiDOC by document ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/swiDOC/actions/get-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a swiDOC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swiDOC/actions/get-document/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swiDOC/actions/get-document/run', {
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
| `documentId` | string | yes | Unique ID of the document to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "base64File": "string",
      "metadata": {
        "archivingEndDate": 1,
        "createdAt": 1,
        "description": "string",
        "fileName": "Ava Chen",
        "filePath": "string",
        "searchAttributes": [
          {}
        ],
        "tags": [
          "string"
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `base64File` | string | File content encoded as base64. |
| `metadata` | object | Document metadata object. |
| `metadata.archivingEndDate` | number | Unix timestamp in milliseconds when archiving ends; 0 means endless. |
| `metadata.createdAt` | number | Unix timestamp in milliseconds when the file was archived. |
| `metadata.description` | string | Document description. |
| `metadata.fileName` | string | Document file name. |
| `metadata.filePath` | string | Document folder path. |
| `metadata.searchAttributes` | array<object> | Search attribute objects. |
| `metadata.tags` | array<string> | Document tags. |

## Native endpoint

Through the native swiDOC API, this operation is `GET /documents/:documentId` (base URL `https://app.swidoc.ch/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document.md) for the provider-specific parameters and requirements.

