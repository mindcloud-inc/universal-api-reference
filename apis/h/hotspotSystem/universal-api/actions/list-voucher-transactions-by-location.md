# HotspotSystem: List Voucher Transactions by Location

Retrieves voucher transactions at a specific location from HotspotSystem.

```
POST https://connect.mindcloud.co/v2/universal/apps/hotspotSystem/actions/list-voucher-transactions-by-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HotspotSystem `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hotspotSystem/actions/list-voucher-transactions-by-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locationId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hotspotSystem/actions/list-voucher-transactions-by-location/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locationId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locationId` | string | yes | The ID of a location. |
| `fields` | string | no | Comma-separated list of response properties to include. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionDateGmt": "string",
      "address": "string",
      "amount": 1,
      "city": "string",
      "companyName": "Ava Chen",
      "countryCode": "string",
      "currency": "string",
      "customer": "string",
      "email": "ava@example.com",
      "id": 1,
      "language": "string",
      "locationId": 1,
      "newsletter": 1,
      "operator": "string",
      "phone": "string",
      "smscountry": "string",
      "state": "string",
      "userAgent": "string",
      "userName": "Ava Chen",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionDateGmt` | string |  |
| `address` | string |  |
| `amount` | number |  |
| `city` | string |  |
| `companyName` | string |  |
| `countryCode` | string |  |
| `currency` | string |  |
| `customer` | string |  |
| `email` | string |  |
| `id` | number |  |
| `language` | string |  |
| `locationId` | number |  |
| `newsletter` | number |  |
| `operator` | string |  |
| `phone` | string |  |
| `smscountry` | string |  |
| `state` | string |  |
| `userAgent` | string |  |
| `userName` | string |  |
| `zip` | string |  |

## Native endpoint

Through the native HotspotSystem API, this operation is `GET /locations/:locationId/transactions/voucher` (base URL `https://api.hotspotsystem.com/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-voucher-transactions-by-location.md) for the provider-specific parameters and requirements.

