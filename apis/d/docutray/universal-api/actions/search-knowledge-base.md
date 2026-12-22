# Docutray: Advanced Search Knowledge Base



```
POST https://connect.mindcloud.co/v2/universal/apps/docutray/actions/search-knowledge-base/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docutray `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docutray/actions/search-knowledge-base/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docutray/actions/search-knowledge-base/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique ID of the Knowledge Base |
| `query` | string | yes | Search query |
| `limit` | number | no | Maximum number of results |
| `similarityThreshold` | number | no | Minimum similarity threshold |
| `includeMetadata` | boolean | no | Include metadata in results |

## Response

```json
{
  "success": true,
  "data": [
    {
      "document": {},
      "similarity": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `document` | object |  |
| `similarity` | number |  |

## Native endpoint

Through the native Docutray API, this operation is `POST api/knowledge-bases/:id/search` (base URL `https://app.docutray.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-knowledge-base.md) for the provider-specific parameters and requirements.

