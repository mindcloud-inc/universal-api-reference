# Google Docs: Insert Text

Inserts text into a Google Docs document.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleDocs/actions/insert-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Docs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleDocs/actions/insert-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "string",
    "locationIndex": 1,
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleDocs/actions/insert-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "string",
      "locationIndex": 1,
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentId` | list<string> | yes | ID of the document to update |
| `locationIndex` | number | yes | Index position where text should be inserted |
| `text` | string | yes | Text to insert |

## Response

```json
{
  "success": true,
  "data": [
    {
      "documentId": "string",
      "writeControl": {
        "requiredRevisionId": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `documentId` | string |  |
| `writeControl.requiredRevisionId` | string |  |

## Native endpoint

Through the native Google Docs API, this operation is `POST /[:documentId]\:batchUpdate` (base URL `https://docs.googleapis.com/v1/documents`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/insert-text.md) for the provider-specific parameters and requirements.

