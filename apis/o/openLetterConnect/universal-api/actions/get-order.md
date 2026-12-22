# Open Letter Connect: Get Order

Retrieves an order from Open Letter Connect.

```
POST https://connect.mindcloud.co/v2/universal/apps/openLetterConnect/actions/get-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open Letter Connect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openLetterConnect/actions/get-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openLetterConnect/actions/get-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The numeric order ID from Open Letter Connect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "backTemplateUrl": "https://example.com",
      "campaign": {
        "deliveryDate": "string",
        "scheduleType": "string"
      },
      "createdBy": "string",
      "creator": {
        "fullName": "Ava Chen",
        "id": "string"
      },
      "id": "string",
      "isLiveMode": true,
      "orgId": "string",
      "product": {
        "productType": "string"
      },
      "source": "string",
      "status": "string",
      "templateUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `backTemplateUrl` | string |  |
| `campaign.deliveryDate` | string |  |
| `campaign.scheduleType` | string |  |
| `createdBy` | string |  |
| `creator.fullName` | string |  |
| `creator.id` | string |  |
| `id` | string |  |
| `isLiveMode` | boolean |  |
| `orgId` | string |  |
| `product.productType` | string |  |
| `source` | string |  |
| `status` | string |  |
| `templateUrl` | string |  |

## Native endpoint

Through the native Open Letter Connect API, this operation is `GET /orders/:id` (base URL `https://api.openletterconnect.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order.md) for the provider-specific parameters and requirements.

