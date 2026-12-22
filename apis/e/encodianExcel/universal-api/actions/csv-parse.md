# Encodian - Excel: CSV - Parse

Parses a CSV file into JSON in Encodian - Excel.

```
POST https://connect.mindcloud.co/v2/universal/apps/encodianExcel/actions/csv-parse/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Encodian - Excel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianExcel/actions/csv-parse/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileContent": "bmFtZSxhbW91bnQKQWxpY2UsMTAKQm9iLDIwCg=="
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianExcel/actions/csv-parse/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileContent": "bmFtZSxhbW91bnQKQWxpY2UsMTAKQm9iLDIwCg=="
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileContent` | file | yes | The file content of the source CSV file. Default: `bmFtZSxhbW91bnQKQWxpY2UsMTAKQm9iLDIwCg==`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `delimiter` | string | no | Set the CSV delimiter. Defaults to comma. Default: `,`. |
| `encoding` | list<string> | no | One of: `ASCII`, `ISO88591`, `ISO88592`, `Latin1`, `UTF8`. Default: `UTF8`. |
| `csvColumnHeaders` | string | no | Optional comma-delimited column headers. |
| `skipFirstLine` | boolean | no | Skip the first line when the CSV contains headers. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "csvData": "string",
      "Errors": [
        "string"
      ],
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
| `csvData` | string | Parsed CSV data in JSON format. |
| `Errors` | array<string> | Errors returned by Encodian. |
| `HttpStatusCode` | number | HTTP status code returned by Encodian. |
| `HttpStatusMessage` | string | HTTP status message returned by Encodian. |
| `OperationId` | string | Unique Encodian operation ID. |
| `OperationStatus` | string | Encodian operation status. |

## Native endpoint

Through the native Encodian - Excel API, this operation is `POST /api/v1/Excel/ParseCsv` (base URL `https://api.apps-encodian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/csv-parse.md) for the provider-specific parameters and requirements.

