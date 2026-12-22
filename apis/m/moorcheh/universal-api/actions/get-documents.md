# Moorcheh: Get Documents

Retrieves specific documents from a Moorcheh namespace by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/moorcheh/actions/get-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moorcheh `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moorcheh/actions/get-documents/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moorcheh/actions/get-documents/run', {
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
| `namespace_name` | string | yes | Name of the namespace containing the documents. |
| `ids[]` | array<string> | yes | Array of document IDs to retrieve. Moorcheh allows up to 100 IDs per request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "found_items": 1,
      "items": [
        {
          "id": "string",
          "metadata": {},
          "text": "string"
        }
      ],
      "message": "string",
      "not_found_ids": [
        "string"
      ],
      "requested_ids": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `found_items` | number | Number of items found. |
| `items` | array<object> | Retrieved document objects. |
| `items[].id` | string | Document ID. |
| `items[].metadata` | object | Document metadata. |
| `items[].text` | string | Document text. |
| `message` | string | Human-readable retrieval message. |
| `not_found_ids` | array<string> | IDs not found in partial responses. |
| `requested_ids` | number | Number of requested IDs. |
| `status` | string | Retrieval status. |

## Native endpoint

Through the native Moorcheh API, this operation is `POST /namespaces/:namespace_name/documents/get` (base URL `https://api.moorcheh.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-documents.md) for the provider-specific parameters and requirements.

