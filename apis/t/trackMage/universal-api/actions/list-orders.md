# TrackMage: List Orders

Retrieves orders from your TrackMage account.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackMage/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrackMage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackMage/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackMage/actions/list-orders/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | The collection page number Default: `1`. |
| `itemsPerPage` | number | no | The number of items per page Default: `30`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingAddress": {
        "addressLine1": "string",
        "addressLine2": "string",
        "city": "string",
        "company": "string",
        "country": "string",
        "countryIso2": "string",
        "firstName": "Ava",
        "lastName": "Chen",
        "postcode": "string",
        "state": "string"
      },
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "email": "ava@example.com",
      "externalSourceIntegration": "string",
      "externalSourceIntegrationType": "string",
      "externalSourceSyncId": "string",
      "externalSourceUrl": "https://example.com",
      "fulfillmentStatus": "string",
      "id": "string",
      "orderNumber": "string",
      "orderStatus": {
        "code": "string",
        "description": "string",
        "id": "string",
        "title": "string"
      },
      "orderType": "string",
      "phoneNumber": "string",
      "readonly": true,
      "shipmentsWithoutTrackingCount": 1,
      "shippingAddress": {
        "addressLine1": "string",
        "addressLine2": "string",
        "city": "string",
        "company": "string",
        "country": "string",
        "countryIso2": "string",
        "firstName": "Ava",
        "lastName": "Chen",
        "postcode": "string",
        "state": "string"
      },
      "subtotal": "string",
      "total": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingAddress` | object |  |
| `billingAddress.addressLine1` | string |  |
| `billingAddress.addressLine2` | string |  |
| `billingAddress.city` | string |  |
| `billingAddress.company` | string |  |
| `billingAddress.country` | string |  |
| `billingAddress.countryIso2` | string |  |
| `billingAddress.firstName` | string |  |
| `billingAddress.lastName` | string |  |
| `billingAddress.postcode` | string |  |
| `billingAddress.state` | string |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `email` | string |  |
| `externalSourceIntegration` | string |  |
| `externalSourceIntegrationType` | string |  |
| `externalSourceSyncId` | string |  |
| `externalSourceUrl` | string |  |
| `fulfillmentStatus` | string |  |
| `id` | string |  |
| `orderNumber` | string |  |
| `orderStatus` | object |  |
| `orderStatus.code` | string |  |
| `orderStatus.description` | string |  |
| `orderStatus.id` | string |  |
| `orderStatus.title` | string |  |
| `orderType` | string |  |
| `phoneNumber` | string |  |
| `readonly` | boolean |  |
| `shipmentsWithoutTrackingCount` | number |  |
| `shippingAddress` | object |  |
| `shippingAddress.addressLine1` | string |  |
| `shippingAddress.addressLine2` | string |  |
| `shippingAddress.city` | string |  |
| `shippingAddress.company` | string |  |
| `shippingAddress.country` | string |  |
| `shippingAddress.countryIso2` | string |  |
| `shippingAddress.firstName` | string |  |
| `shippingAddress.lastName` | string |  |
| `shippingAddress.postcode` | string |  |
| `shippingAddress.state` | string |  |
| `subtotal` | string |  |
| `total` | string |  |
| `updatedAt` | date |  |
| `workspace` | string |  |

## Native endpoint

Through the native TrackMage API, this operation is `GET /orders` (base URL `https://api.trackmage.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

