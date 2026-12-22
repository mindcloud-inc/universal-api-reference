# Jetbuilt: Get Purchase Order



```
POST https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-purchase-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jetbuilt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-purchase-order/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jetbuilt/actions/get-purchase-order/run', {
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
| `id` | string | yes |  |
| `project_id` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customId": "string",
      "defaultShip": "string",
      "id": 1,
      "notes": "string",
      "projectId": 1,
      "purchasingSourceId": 1,
      "shipAddress": {
        "city": "Ava Chen",
        "country": "string",
        "postalCode": "string",
        "region": "string",
        "street": "string"
      },
      "shipName": "Ava Chen",
      "shippingOption": "string",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `customId` | string |  |
| `defaultShip` | string |  |
| `id` | number |  |
| `notes` | string |  |
| `projectId` | number |  |
| `purchasingSourceId` | number |  |
| `shipAddress.city` | string |  |
| `shipAddress.country` | string |  |
| `shipAddress.postalCode` | string |  |
| `shipAddress.region` | string |  |
| `shipAddress.street` | string |  |
| `shipName` | string |  |
| `shippingOption` | string |  |
| `status` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Jetbuilt API, this operation is `GET purchase_orders/[:id]` (base URL `https://app.jetbuilt.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-purchase-order.md) for the provider-specific parameters and requirements.

