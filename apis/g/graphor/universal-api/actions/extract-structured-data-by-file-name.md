# Graphor: Extract Structured Data By File Name

Extracts structured data from Graphor documents by file name.

```
POST https://connect.mindcloud.co/v2/universal/apps/graphor/actions/extract-structured-data-by-file-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Graphor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/graphor/actions/extract-structured-data-by-file-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileNames": "Ava Chen",
    "outputSchema": "string",
    "userInstruction": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/graphor/actions/extract-structured-data-by-file-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileNames": "Ava Chen",
      "outputSchema": "string",
      "userInstruction": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileNames` | string | yes | Deprecated list of file names to extract from when file IDs are not available. |
| `outputSchema` | string | yes | JSON Schema describing the extraction result structure. |
| `userInstruction` | string | yes | Natural-language instructions that guide the extraction. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fileIds": [
        "string"
      ],
      "fileNames": [
        "Ava Chen"
      ],
      "rawJson": "string",
      "structuredOutput": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fileIds` | array<string> |  |
| `fileNames` | array<string> |  |
| `rawJson` | string |  |
| `structuredOutput` | object |  |

## Native endpoint

Through the native Graphor API, this operation is `POST /run-extraction` (base URL `https://sources.graphorlm.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-structured-data-by-file-name.md) for the provider-specific parameters and requirements.

