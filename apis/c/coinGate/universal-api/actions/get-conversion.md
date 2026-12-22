# CoinGate: Get Conversion

Retrieves a currency conversion from CoinGate by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/get-conversion/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinGate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/get-conversion/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/get-conversion/run', {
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
| `id` | string | yes | CoinGate conversion ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseAmount": "string",
      "baseLedgerAccount": {
        "balance": "string",
        "id": "string"
      },
      "id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseAmount` | string |  |
| `baseLedgerAccount.balance` | string |  |
| `baseLedgerAccount.id` | string |  |
| `id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native CoinGate API, this operation is `GET /ledger/conversions/:id` (base URL `https://api.coingate.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-conversion.md) for the provider-specific parameters and requirements.

