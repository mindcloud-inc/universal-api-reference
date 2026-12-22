# Data Blaze: List Table Fields

Retrieves table fields from Data Blaze.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataBlaze/actions/list-table-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Data Blaze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataBlaze/actions/list-table-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataBlaze/actions/list-table-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen",
      "primary": true,
      "read_only": true,
      "table_id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Data Blaze field ID. |
| `name` | string | Field display name. |
| `primary` | boolean | Whether the field is the primary column. |
| `read_only` | boolean | Whether the field is read-only. |
| `table_id` | string | Owning table ID. |
| `type` | string | Field type. |

## Native endpoint

Through the native Data Blaze API, this operation is `GET /api/database/fields/table/6S69TxVQg3kaNMphZCdHyV/` (base URL `https://data-api.blaze.today`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-table-fields.md) for the provider-specific parameters and requirements.

