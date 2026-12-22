# Histre: Remove Note from Collections

Removes a note from collections in Histre.

```
POST https://connect.mindcloud.co/v2/universal/apps/histre/actions/remove-note-from-collections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Histre `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/histre/actions/remove-note-from-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "urlItemItemId": "https://example.com",
    "bookIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/histre/actions/remove-note-from-collections/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "urlItemItemId": "https://example.com",
      "bookIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `urlItemItemId` | string | yes | Histre URL item ID to remove from the selected collections. |
| `bookIds[]` | array<string> | yes | One or more Histre collection IDs from which the note will be removed. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Histre API returns.

## Native endpoint

Through the native Histre API, this operation is `POST /api/v1/collections/remove_note/` (base URL `https://histre.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-note-from-collections.md) for the provider-specific parameters and requirements.

