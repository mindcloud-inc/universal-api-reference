# Encodian: Word Compare

Compares Word or PDF documents in Encodian.

```
POST https://connect.mindcloud.co/v2/universal/apps/encodian/actions/word-compare/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Encodian `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodian/actions/word-compare/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileContentOne": "string",
    "fileContentTwo": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodian/actions/word-compare/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileContentOne": "string",
      "fileContentTwo": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileContentOne` | string | yes | A Base64 encoded representation of the first file to compare. |
| `fileContentTwo` | string | yes | A Base64 encoded representation of the second file to compare. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `author` | string | no | Set the author name used to denote differences in the output document. |
| `ignoreFormatting` | boolean | no | Specifies whether to ignore document formatting differences. |
| `caseInsensitive` | boolean | no | Specifies whether to compare differences in documents as case insensitive. |
| `ignoreComments` | boolean | no | Specifies whether to compare differences in comments. |
| `ignoreTables` | boolean | no | Specifies whether to compare differences in table data. |
| `ignoreFields` | boolean | no | Specifies whether to compare differences in fields. |
| `ignoreFootnotes` | boolean | no | Specifies whether to compare differences in footnotes and endnotes. |
| `ignoreTextboxes` | boolean | no | Specifies whether to compare differences in text boxes. |
| `ignoreHeadersAndFooters` | boolean | no | Specifies whether to compare differences in headers and footers. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Errors": [
        "string"
      ],
      "FileContent": "string",
      "Filename": "Ava Chen",
      "HttpStatusCode": 1,
      "HttpStatusMessage": "string",
      "OperationId": "string",
      "OperationStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Errors` | array<string> |  |
| `FileContent` | string |  |
| `Filename` | string |  |
| `HttpStatusCode` | number |  |
| `HttpStatusMessage` | string |  |
| `OperationId` | string |  |
| `OperationStatus` | string |  |

## Native endpoint

Through the native Encodian API, this operation is `POST /api/v1/Word/CompareWordDocuments` (base URL `https://api.apps-encodian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/word-compare.md) for the provider-specific parameters and requirements.

