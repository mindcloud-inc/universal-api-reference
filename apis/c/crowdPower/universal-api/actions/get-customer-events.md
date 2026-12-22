# CrowdPower: Get Customer Events

Retrieves events for a customer in CrowdPower.

```
POST https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-customer-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CrowdPower `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-customer-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-customer-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | yes | Customer identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": 1,
      "customer_id": "string",
      "event": {},
      "id": "string",
      "properties": {},
      "updated_at": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | number |  |
| `customer_id` | string |  |
| `event` | object |  |
| `id` | string |  |
| `properties` | object |  |
| `updated_at` | number |  |

## Native endpoint

Through the native CrowdPower API, this operation is `GET customers/:customer_id/events` (base URL `https://api.crowdpower.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer-events.md) for the provider-specific parameters and requirements.

