# TrueLayer: Get Data Account Direct Debits

Retrieves data account direct debits from TrueLayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/get-data-account-direct-debits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrueLayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/get-data-account-direct-debits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "account_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/get-data-account-direct-debits/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "account_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `account_id` | string | yes | TrueLayer Data API account ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "direct_debit_id": "string",
      "name": "Ava Chen",
      "previous_payment_amount": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string |  |
| `direct_debit_id` | string |  |
| `name` | string |  |
| `previous_payment_amount` | number |  |
| `status` | string |  |

## Native endpoint

Through the native TrueLayer API, this operation is `GET /data/v1/accounts/:account_id/direct_debits` (base URL `https://api.truelayer-sandbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-account-direct-debits.md) for the provider-specific parameters and requirements.

