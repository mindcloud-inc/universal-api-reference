# SignalWire: Search Documents

Searches documents in SignalWire by query string.

```
POST https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/search-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SignalWire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/search-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "queryString": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/search-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "queryString": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tags[]` | array<string> | no | Document tags. |
| `documentId` | string | no | Unique ID of a Document. |
| `queryString` | string | yes | Search term. |
| `distance` | number | no | Specifies how closely related the query is to the document. Low distance means high relevance and similarity. High distance means low relevance and similarity. |
| `count` | number | no | Specifies number of returned Chunks. |
| `language` | string | no | Language of the Document. |
| `posToExpand[]` | array<string> | no | Part of Speech considered for expansion or analysis. |
| `maxSynonyms` | number | no | Maximum number of synonyms to consider. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "document_id": "string",
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `document_id` | string | Unique ID of the Document. |
| `text` | string | A search result. |

## Native endpoint

Through the native SignalWire API, this operation is `POST /datasphere/documents/search` (base URL `https://mindcloud.signalwire.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-documents.md) for the provider-specific parameters and requirements.

