# Softr: Delete Table Field



```
POST https://connect.mindcloud.co/v2/universal/apps/softr/actions/delete-table-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Softr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/softr/actions/delete-table-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string",
    "tableId": "string",
    "fieldId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/softr/actions/delete-table-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "string",
      "tableId": "string",
      "fieldId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `databaseId` | string | yes | The database ID that contains the table. |
| `tableId` | string | yes | The table ID that contains the field. |
| `fieldId` | string | yes | The field ID to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fieldId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fieldId` | string |  |

## Native endpoint

Through the native Softr API, this operation is `DELETE /databases/:databaseId/tables/:tableId/fields/:fieldId` (base URL `https://tables-api.softr.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-table-field.md) for the provider-specific parameters and requirements.

