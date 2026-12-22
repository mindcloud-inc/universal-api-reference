# Coda: Update Row

Updates a row in a Coda table.

```
POST https://connect.mindcloud.co/v2/universal/apps/coda/actions/update-row/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coda/actions/update-row/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string",
    "tableIdOrName": "Ava Chen",
    "rowIdOrName": "Ava Chen",
    "row": {},
    "row.cells[]": [
      {}
    ],
    "row.cells[].column": "string",
    "row.cells[].value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coda/actions/update-row/run', {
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
      "rowIdOrName": "Ava Chen",
      "row": {},
      "row.cells[]": [{}],
      "row.cells[].column": "string",
      "row.cells[].value": "string"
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
| `rowIdOrName` | list | yes |  |
| `disableParsing` | boolean | no |  |
| `row` | object | yes |  |
| `row.cells[]` | array<object> | yes |  |
| `row.cells[].column` | list | yes |  |
| `row.cells[].value` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "requestId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `requestId` | string |  |

## Native endpoint

Through the native Coda API, this operation is `PUT /docs/:docId/tables/:tableIdOrName/rows/:rowIdOrName` (base URL `https://coda.io/apis/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-row.md) for the provider-specific parameters and requirements.

