# Crossmint: List Wallet Transfers

Retrieves wallet transfer activity from Crossmint.

```
POST https://connect.mindcloud.co/v2/universal/apps/crossmint/actions/list-wallet-transfers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crossmint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crossmint/actions/list-wallet-transfers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "walletLocator": "email:user@example.com:evm:smart",
    "chain": "base-sepolia",
    "tokens": "base-sepolia:usdxm",
    "status": "successful"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crossmint/actions/list-wallet-transfers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "walletLocator": "email:user@example.com:evm:smart",
      "chain": "base-sepolia",
      "tokens": "base-sepolia:usdxm",
      "status": "successful"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `walletLocator` | string | yes | Wallet locator using the Crossmint wallet locator formats. Example: `email:user@example.com:evm:smart`. |
| `chain` | string | yes | Blockchain network to query. Default: `base-sepolia`. |
| `tokens` | string | yes | Comma-separated list of tokens or token locator strings. Default: `base-sepolia:usdxm`. |
| `status` | string | yes | Transfer status to query. Default: `successful`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Crossmint API returns.

## Native endpoint

Through the native Crossmint API, this operation is `GET /unstable/wallets/:walletLocator/transfers` (base URL `https://staging.crossmint.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-wallet-transfers.md) for the provider-specific parameters and requirements.

