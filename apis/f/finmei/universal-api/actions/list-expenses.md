# Finmei: List Expenses



```
POST https://connect.mindcloud.co/v2/universal/apps/finmei/actions/list-expenses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finmei `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finmei/actions/list-expenses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finmei/actions/list-expenses/run', {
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
      "data": [
        {
          "createdAt": 1,
          "currency": "string",
          "date": "string",
          "id": "string",
          "seller": "string",
          "total": 1,
          "updatedAt": 1
        }
      ],
      "meta": {
        "currentPage": 1,
        "lastPage": 1,
        "path": "string",
        "perPage": 1,
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data[].createdAt` | number |  |
| `data[].currency` | string |  |
| `data[].date` | string |  |
| `data[].id` | string |  |
| `data[].seller` | string |  |
| `data[].total` | number |  |
| `data[].updatedAt` | number |  |
| `meta.currentPage` | number |  |
| `meta.lastPage` | number |  |
| `meta.path` | string |  |
| `meta.perPage` | number |  |
| `meta.total` | number |  |

## Native endpoint

Through the native Finmei API, this operation is `GET /expenses` (base URL `https://app.finmei.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-expenses.md) for the provider-specific parameters and requirements.

