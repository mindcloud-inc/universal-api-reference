# Fillout Forms: Get Record by ID

Retrieves a record by ID from Fillout.

```
POST https://connect.mindcloud.co/v2/universal/apps/filloutForms/actions/get-record-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fillout Forms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filloutForms/actions/get-record-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "base_abc123",
    "tableId": "tbl_abc123",
    "recordId": "d4b3c2a3-c46b-46a1-a8ec-81b664bb41cb"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/filloutForms/actions/get-record-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "base_abc123",
      "tableId": "tbl_abc123",
      "recordId": "d4b3c2a3-c46b-46a1-a8ec-81b664bb41cb"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `databaseId` | string | yes | The unique identifier of the database. Example: `base_abc123`. |
| `tableId` | string | yes | The unique identifier of the table. You can also use the table name instead of the ID. Example: `tbl_abc123`. |
| `recordId` | string | yes | The UUID of the record. Example: `d4b3c2a3-c46b-46a1-a8ec-81b664bb41cb`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "data": {},
      "fields": {},
      "id": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | Record creation timestamp. |
| `data` | object | Record values keyed by field IDs. |
| `fields` | object | Record values keyed by field names. |
| `id` | string | Record identifier. |
| `updatedAt` | string | Record update timestamp. |

## Native endpoint

Through the native Fillout Forms API, this operation is `GET https://tables.fillout.com/api/v1/bases/:databaseId/tables/:tableId/records/:recordId` (base URL `https://api.fillout.com/v1/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-record-by-id.md) for the provider-specific parameters and requirements.

