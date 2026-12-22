# Tidely: List Categories For Planned Transactions



```
POST https://connect.mindcloud.co/v2/universal/apps/tidely/actions/list-categories-for-planned-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tidely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tidely/actions/list-categories-for-planned-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tidely/actions/list-categories-for-planned-transactions/run', {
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
      "enabledForPlannedTransactions": true,
      "id": 1,
      "name": "Ava Chen",
      "parentId": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `enabledForPlannedTransactions` | boolean | Whether the category can be used for planned transactions. |
| `id` | number | Tidely category ID. |
| `name` | string | Category name. |
| `parentId` | number | Parent category ID when present. |
| `type` | string | Tidely category type. |

## Native endpoint

Through the native Tidely API, this operation is `GET /api/v1/open-api/categories` (base URL `https://api.tidely.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-categories-for-planned-transactions.md) for the provider-specific parameters and requirements.

