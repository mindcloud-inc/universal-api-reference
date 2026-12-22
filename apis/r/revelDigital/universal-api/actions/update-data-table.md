# Revel Digital: Update Data Table



```
POST https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/update-data-table/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Revel Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/update-data-table/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tableId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/update-data-table/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tableId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tableId` | string | yes | Unique identifier of the data table. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cacheTtlSeconds": 1,
      "columns": [
        {}
      ],
      "createdAt": "string",
      "description": "string",
      "groupId": "string",
      "id": "string",
      "name": "Ava Chen",
      "rowCount": 1,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cacheTtlSeconds` | number |  |
| `columns` | array<object> |  |
| `createdAt` | string |  |
| `description` | string |  |
| `groupId` | string |  |
| `id` | string |  |
| `name` | string |  |
| `rowCount` | number |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Revel Digital API, this operation is `PUT /datatables/:tableId` (base URL `https://api.reveldigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-data-table.md) for the provider-specific parameters and requirements.

