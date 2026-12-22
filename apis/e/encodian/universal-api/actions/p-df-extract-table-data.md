# Encodian: PDF Extract Table Data

Extracts PDF table data in Encodian.

```
POST https://connect.mindcloud.co/v2/universal/apps/encodian/actions/p-df-extract-table-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Encodian `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodian/actions/p-df-extract-table-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileContent": "string",
    "extract": "First"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodian/actions/p-df-extract-table-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileContent": "string",
      "extract": "First"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileContent` | string | yes | A Base64 encoded representation of the PDF file to be processed. |
| `extract` | string | yes | Specify the table to extract. Example: `First`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startPage` | number | no | Specifies the page number to start extracting tables from. |
| `endPage` | number | no | Specifies the page number to stop extracting tables on. |
| `tableIndex` | number | no | If Extract is set to Custom, specify the index of the table to extract. |
| `hasHeaderRow` | boolean | no | Set whether the first row is a header row. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errors": [
        "string"
      ],
      "httpStatusCode": 1,
      "httpStatusMessage": "string",
      "operationId": "string",
      "operationStatus": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errors` | array<string> | Errors returned by Encodian, if any. |
| `httpStatusCode` | number | The HTTP status code returned by Encodian. |
| `httpStatusMessage` | string | The HTTP status message returned by Encodian. |
| `operationId` | string | The Encodian operation ID. |
| `operationStatus` | string | The Encodian operation status. |
| `result` | string | The extracted table data as a JSON string. |

## Native endpoint

Through the native Encodian API, this operation is `POST /api/v1/PDF/PdfExtractTableData` (base URL `https://api.apps-encodian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/p-df-extract-table-data.md) for the provider-specific parameters and requirements.

