# Grist: Delete Column

Deletes a column from a Grist table.

```
POST https://connect.mindcloud.co/v2/universal/apps/grist/actions/delete-column/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grist/actions/delete-column/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string",
    "tableId": "string",
    "colId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grist/actions/delete-column/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docId": "string",
      "tableId": "string",
      "colId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `docId` | string | yes | Document ID |
| `tableId` | string | yes | Table ID (e.g. Table1) |
| `colId` | string | yes | Column ID to delete |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string | Empty response body. Grist docs for DELETE /docs/{docId}/tables/{tableId}/columns/{colId} document HTTP 200 with 'Nothing returned'. |

## Native endpoint

Through the native Grist API, this operation is `DELETE /docs/:docId/tables/:tableId/columns/:colId` (base URL `https://docs.getgrist.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-column.md) for the provider-specific parameters and requirements.

