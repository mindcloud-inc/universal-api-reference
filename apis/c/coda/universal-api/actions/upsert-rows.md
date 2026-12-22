# Coda: Upsert Rows

Inserts or updates rows in a Coda table.

```
POST https://connect.mindcloud.co/v2/universal/apps/coda/actions/upsert-rows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coda/actions/upsert-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string",
    "tableIdOrName": "Ava Chen",
    "rows[]": [
      {}
    ],
    "rows[].cells[]": [
      {}
    ],
    "rows[].cells[].column": "string",
    "rows[].cells[].value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coda/actions/upsert-rows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docId": "string",
      "tableIdOrName": "Ava Chen",
      "rows[]": [{}],
      "rows[].cells[]": [{}],
      "rows[].cells[].column": "string",
      "rows[].cells[].value": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `docId` | list | yes |  |
| `tableIdOrName` | list | yes |  |
| `disableParsing` | boolean | no |  |
| `rows[]` | array<object> | yes |  |
| `keyColumns[]` | array<string> | no |  |
| `rows[].cells[]` | array<object> | yes |  |
| `rows[].cells[].column` | list | yes |  |
| `rows[].cells[].value` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedRowIds": [
        "string"
      ],
      "requestId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedRowIds` | array<string> |  |
| `requestId` | string |  |

## Native endpoint

Through the native Coda API, this operation is `POST /docs/:docId/tables/:tableIdOrName/rows` (base URL `https://coda.io/apis/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-rows.md) for the provider-specific parameters and requirements.

