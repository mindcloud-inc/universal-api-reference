# Moorcheh: Delete Documents

Deletes documents from a Moorcheh namespace by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/moorcheh/actions/delete-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moorcheh `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moorcheh/actions/delete-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "namespace_name": "Ava Chen",
    "ids[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moorcheh/actions/delete-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "namespace_name": "Ava Chen",
      "ids[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `namespace_name` | string | yes | Name of the text namespace containing documents to delete. |
| `ids[]` | array<string> | yes | Array of document IDs to permanently delete. Moorcheh allows up to 1000 IDs per request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actual_deletions": 1,
      "message": "string",
      "remaining_items": 1,
      "requested_deletions": 1,
      "requested_ids": [
        "string"
      ],
      "status": "string",
      "unprocessed_ids": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actual_deletions` | number | Number of IDs actually deleted. |
| `message` | string | Human-readable deletion message. |
| `remaining_items` | number | Items remaining in the namespace. |
| `requested_deletions` | number | Number of IDs requested for deletion. |
| `requested_ids` | array<string> | IDs requested for deletion. |
| `status` | string | Deletion status. |
| `unprocessed_ids` | array<string> | IDs not processed in partial responses. |

## Native endpoint

Through the native Moorcheh API, this operation is `POST /namespaces/:namespace_name/documents/delete` (base URL `https://api.moorcheh.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-documents.md) for the provider-specific parameters and requirements.

