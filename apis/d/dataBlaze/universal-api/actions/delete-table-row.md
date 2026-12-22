# Data Blaze: Delete Table Row

Deletes an existing table row from Data Blaze.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataBlaze/actions/delete-table-row/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Data Blaze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataBlaze/actions/delete-table-row/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "rowId": "43iv2oFvcdRKAHpnf1RKdE"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataBlaze/actions/delete-table-row/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "rowId": "43iv2oFvcdRKAHpnf1RKdE"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rowId` | string | yes | Mindcloud row ID to delete. Example: `43iv2oFvcdRKAHpnf1RKdE`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Deleted row ID when a client or mapper surfaces it; Data Blaze DELETE may otherwise return an empty success body. |

## Native endpoint

Through the native Data Blaze API, this operation is `DELETE /api/database/rows/table/6S69TxVQg3kaNMphZCdHyV/{rowId}/` (base URL `https://data-api.blaze.today`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-table-row.md) for the provider-specific parameters and requirements.

