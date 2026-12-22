# Readwise: Remove Tags From Reader Highlight

Removes tags from a highlight in Readwise Reader.

```
POST https://connect.mindcloud.co/v2/universal/apps/readwise/actions/remove-tags-from-reader-highlight/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Readwise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/readwise/actions/remove-tags-from-reader-highlight/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "params.arguments.document_id": "string",
    "params.arguments.highlight_document_id": "string",
    "params.arguments.tag_names": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/readwise/actions/remove-tags-from-reader-highlight/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "params.arguments.document_id": "string",
      "params.arguments.highlight_document_id": "string",
      "params.arguments.tag_names": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params.arguments.document_id` | string | yes | Reader document ID containing the highlight. |
| `params.arguments.highlight_document_id` | string | yes | Reader highlight document ID. |
| `params.arguments.tag_names` | string | yes | Tag names to remove. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        {}
      ],
      "isError": true,
      "jsonrpc": "string",
      "result": {},
      "structuredContent": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | array<object> |  |
| `isError` | boolean |  |
| `jsonrpc` | string |  |
| `result` | object |  |
| `structuredContent` | object |  |

## Native endpoint

Through the native Readwise API, this operation is `POST https://mcp2.readwise.io/mcp` (base URL `https://readwise.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-tags-from-reader-highlight.md) for the provider-specific parameters and requirements.

