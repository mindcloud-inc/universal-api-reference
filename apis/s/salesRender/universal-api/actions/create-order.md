# SalesRender: Create Order

Creates a new order in SalesRender.

```
POST https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/create-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SalesRender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/create-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "mutation CreateOrder($input: AddOrderInput!) {\n  orderMutation {\n    addOrder(input: $input) {\n      id\n      createdAt\n      updatedAt\n      exception\n    }\n  }\n}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/create-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "mutation CreateOrder($input: AddOrderInput!) {\n  orderMutation {\n    addOrder(input: $input) {\n      id\n      createdAt\n      updatedAt\n      exception\n    }\n  }\n}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables` | object | no | GraphQL variables object. Set `input` to a valid AddOrderInput payload. Default: `{"input":{}}`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | GraphQL mutation to execute. Default: `mutation CreateOrder($input: AddOrderInput!) {\n  orderMutation {\n    addOrder(input: $input) {\n      id\n      createdAt\n      updatedAt\n      exception\n    }\n  }\n}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "orderMutation": {
          "addOrder": {
            "createdAt": "2026-05-07T12:00:00.000Z",
            "exception": "string",
            "id": "string",
            "updatedAt": "2026-05-07T12:00:00.000Z"
          }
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
| `data.orderMutation.addOrder.createdAt` | date |  |
| `data.orderMutation.addOrder.exception` | string |  |
| `data.orderMutation.addOrder.id` | string |  |
| `data.orderMutation.addOrder.updatedAt` | date |  |

## Native endpoint

Through the native SalesRender API, this operation is `POST :companyId/CRM` (base URL `https://de.backend.salesrender.com/companies`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-order.md) for the provider-specific parameters and requirements.

