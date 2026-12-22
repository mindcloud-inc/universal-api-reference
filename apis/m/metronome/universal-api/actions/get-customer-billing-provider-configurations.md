# Metronome: Get Customer Billing Provider Configurations

Retrieves customer billing provider configurations from Metronome.

```
POST https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-customer-billing-provider-configurations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metronome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-customer-billing-provider-configurations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-customer-billing-provider-configurations/run', {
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
| `customerId` | string | yes | The customer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived_at": "string",
      "billing_provider": "string",
      "customer_id": "string",
      "delivery_method": "string",
      "delivery_method_id": "string",
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived_at` | string |  |
| `billing_provider` | string |  |
| `customer_id` | string |  |
| `delivery_method` | string |  |
| `delivery_method_id` | string |  |
| `id` | string |  |

## Native endpoint

Through the native Metronome API, this operation is `POST /v1/getCustomerBillingProviderConfigurations` (base URL `https://api.metronome.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer-billing-provider-configurations.md) for the provider-specific parameters and requirements.

