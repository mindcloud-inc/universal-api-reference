# Everbill: Add Order Item

Creates a new order item in Everbill.

```
POST https://connect.mindcloud.co/v2/universal/apps/everbill/actions/add-order-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Everbill `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/everbill/actions/add-order-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/everbill/actions/add-order-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Everbill record ID. |
| `article_id` | number | no | article_id request body field. |
| `new` | boolean | no | new request body field. |
| `name` | string | no | name request body field. |
| `quantity` | number | no | quantity request body field. |
| `description` | string | no | description request body field. |
| `unit` | string | no | unit request body field. |
| `price` | number | no | price request body field. |
| `ust` | number | no | ust request body field. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Everbill API returns.

## Native endpoint

Through the native Everbill API, this operation is `POST /orders/add_item/:id` (base URL `https://api.everbill.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-order-item.md) for the provider-specific parameters and requirements.

