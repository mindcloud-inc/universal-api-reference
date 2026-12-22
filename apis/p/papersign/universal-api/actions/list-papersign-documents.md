# Papersign: List Papersign Documents



```
POST https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Papersign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-documents/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "has_more": true,
      "limit": 1,
      "results": {
        "documents": [
          {
            "completed_at_utc": "2026-05-07T12:00:00.000Z",
            "created_at_utc": "2026-05-07T12:00:00.000Z",
            "folder": {
              "id": 1,
              "name": "Ava Chen",
              "space_id": 1
            },
            "id": "string",
            "name": "Ava Chen",
            "sent_at_utc": "2026-05-07T12:00:00.000Z",
            "space": {
              "id": 1,
              "name": "Ava Chen"
            },
            "status": "string",
            "updated_at_utc": "2026-05-07T12:00:00.000Z"
          }
        ]
      },
      "skip": 1,
      "status": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `has_more` | boolean | Whether more documents are available. |
| `limit` | number | The page size used for the response. |
| `results.documents[].completed_at_utc` | date | The time the document was completed. |
| `results.documents[].created_at_utc` | date | The time the document was created. |
| `results.documents[].folder.id` | number | The unique identifier of the folder. |
| `results.documents[].folder.name` | string | The name of the folder. |
| `results.documents[].folder.space_id` | number | The unique identifier of the space that owns the folder. |
| `results.documents[].id` | string | The unique identifier of the document. |
| `results.documents[].name` | string | The name of the document. |
| `results.documents[].sent_at_utc` | date | The time the document was sent. |
| `results.documents[].space.id` | number | The unique identifier of the space. |
| `results.documents[].space.name` | string | The name of the space. |
| `results.documents[].status` | string | The status of the document. |
| `results.documents[].updated_at_utc` | date | The time the document was last updated. |
| `skip` | number | The number of skipped records. |
| `status` | string | Response status. |
| `total` | number | The total number of documents. |

## Native endpoint

Through the native Papersign API, this operation is `GET /papersign/documents` (base URL `https://api.paperform.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-papersign-documents.md) for the provider-specific parameters and requirements.

