# Torque: Get Enso Approval Transaction



```
POST https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-enso-approval-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Torque `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-enso-approval-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromAddress": "string",
    "tokenAddress": "string",
    "amount": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-enso-approval-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromAddress": "string",
      "tokenAddress": "string",
      "amount": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromAddress` | string | yes | Wallet address that would approve token spending. |
| `tokenAddress` | string | yes | Token contract address. |
| `chainId` | number | no | Blockchain chain ID. Defaults to Ethereum mainnet when Torque provides a default. |
| `amount` | string | yes | Amount in wei. |
| `routingStrategy` | list | no | Routing strategy. Torque defaults to router. One of: `0`, `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approvalData": {},
      "approvalNeeded": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approvalData` | object |  |
| `approvalNeeded` | boolean |  |

## Native endpoint

Through the native Torque API, this operation is `POST /enso/approval` (base URL `https://app.torque.fi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-enso-approval-transaction.md) for the provider-specific parameters and requirements.

