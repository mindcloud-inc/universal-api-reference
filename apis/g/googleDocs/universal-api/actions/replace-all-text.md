# Google Docs: Replace All Text

Replaces matching text in a Google Docs document.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleDocs/actions/replace-all-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Docs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleDocs/actions/replace-all-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "string",
    "replacements[].findText": "string",
    "replacements[].replaceWith": "string",
    "replacements[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleDocs/actions/replace-all-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "string",
      "replacements[].findText": "string",
      "replacements[].replaceWith": "string",
      "replacements[]": [{}]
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
| `replacements[].findText` | string | yes | Text to find |
| `replacements[].replaceWith` | string | yes | Replacement text |
| `replacements[]` | array<object> | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `replacements[].matchCase` | boolean | no | Whether text matching should be case-sensitive Default: `false`. |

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

Through the native Google Docs API, this operation is `POST /[:documentId]\:batchUpdate` (base URL `https://docs.googleapis.com/v1/documents`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-all-text.md) for the provider-specific parameters and requirements.

