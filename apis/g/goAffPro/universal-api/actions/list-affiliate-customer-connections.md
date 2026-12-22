# GoAffPro: List Affiliate Customer Connections

Retrieves affiliate customer connections from GoAffPro.

```
POST https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-affiliate-customer-connections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoAffPro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-affiliate-customer-connections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goAffPro/actions/list-affiliate-customer-connections/run', {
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
| `affiliateId` | string | no | Only return connections for this affiliate ID. |
| `customerEmail` | string | no | Only return connections for this customer email address. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "affiliate": {
        "id": 1
      },
      "createdAt": "string",
      "customer": {
        "email": "ava@example.com",
        "name": "Ava Chen"
      },
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliate.id` | number |  |
| `createdAt` | string |  |
| `customer.email` | string |  |
| `customer.name` | string |  |
| `id` | number |  |

## Native endpoint

Through the native GoAffPro API, this operation is `GET /admin/connections` (base URL `https://api.goaffpro.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-affiliate-customer-connections.md) for the provider-specific parameters and requirements.

