# Datumbox: Document Similarity

Compares two documents for similarity in Datumbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/datumbox/actions/document-similarity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datumbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datumbox/actions/document-similarity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "original": "Enter the original clear-text document.",
    "copy": "Enter the comparison clear-text document."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datumbox/actions/document-similarity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "original": "Enter the original clear-text document.",
      "copy": "Enter the comparison clear-text document."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `original` | string | yes | The first clear-text document to compare. Example: `Enter the original clear-text document.`. |
| `copy` | string | yes | The second clear-text document to compare. Example: `Enter the comparison clear-text document.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {},
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | object | Similarity metrics returned for the two submitted documents. |
| `status` | number | Datumbox success flag for the operation. |

## Native endpoint

Through the native Datumbox API, this operation is `POST /DocumentSimilarity.json` (base URL `http://api.datumbox.com/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/document-similarity.md) for the provider-specific parameters and requirements.

