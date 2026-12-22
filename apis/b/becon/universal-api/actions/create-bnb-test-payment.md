# Becon: Create BNB Test Payment

Creates a BNB test payment in Becon.

```
POST https://connect.mindcloud.co/v2/universal/apps/becon/actions/create-bnb-test-payment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Becon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/becon/actions/create-bnb-test-payment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "bnb1grrr33t34bc",
    "currency_id": "6",
    "store_id": "216",
    "sum": "string",
    "transaction_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/becon/actions/create-bnb-test-payment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "bnb1grrr33t34bc",
      "currency_id": "6",
      "store_id": "216",
      "sum": "string",
      "transaction_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | yes | The destination crypto address for the sandbox payment. Default: `bnb1grrr33t34bc`. |
| `currency_id` | string | yes | The Becon currency ID for the test payment. Default: `6`. |
| `store_id` | string | yes | The Becon store ID that owns the test payment. Default: `216`. |
| `sum` | string | yes | The crypto amount to send in the sandbox payment. |
| `transaction_id` | string | yes | The external transaction ID used by the test payment request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Provider status message. |

## Native endpoint

Through the native Becon API, this operation is `POST /v1/test` (base URL `https://external-api.bcon.global/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-bnb-test-payment.md) for the provider-specific parameters and requirements.

