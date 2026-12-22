# SalesRender: List Orders

Retrieves orders from SalesRender.

```
POST https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SalesRender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query { ordersFetcher { orders { id createdAt updatedAt exception } } }"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/list-orders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query { ordersFetcher { orders { id createdAt updatedAt exception } } }"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | GraphQL query to execute against SalesRender. Default: `query {\n  ordersFetcher {\n    orders {\n      id\n      createdAt\n      updatedAt\n      exception\n    }\n  }\n}`. Example: `query { ordersFetcher { orders { id createdAt updatedAt exception } } }`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables` | object | no | Optional GraphQL variables object. Default: `{}`. Example: `Optional JSON variables string`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "ordersFetcher": {
          "orders": [
            {
              "createdAt": "2026-05-07T12:00:00.000Z",
              "exception": "string",
              "id": "string",
              "updatedAt": "2026-05-07T12:00:00.000Z"
            }
          ]
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.ordersFetcher.orders[].createdAt` | date | Order creation timestamp. |
| `data.ordersFetcher.orders[].exception` | string | Order exception text, if any. |
| `data.ordersFetcher.orders[].id` | string | Order ID. |
| `data.ordersFetcher.orders[].updatedAt` | date | Order update timestamp. |

## Native endpoint

Through the native SalesRender API, this operation is `POST :companyId/CRM` (base URL `https://de.backend.salesrender.com/companies`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

