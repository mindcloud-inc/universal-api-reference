# Chainstream: Get Wallet Net Worth Details

Retrieves wallet net worth details from Chainstream.

```
POST https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-wallet-net-worth-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chainstream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-wallet-net-worth-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chain": "string",
    "walletAddress": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-wallet-net-worth-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chain": "string",
      "walletAddress": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chain` | string | yes | A chain name listed in supported networks. |
| `walletAddress` | string | yes | An address of a wallet. |
| `limit` | number | no | Number of results per page. Default: `20`. |
| `direction` | string | no | Pagination direction (next or prev). Default: `next`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | string | no | Pagination cursor. |
| `hours` | number | no | Historical snapshot hours (0 for realtime). Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "amount": "string",
          "logoUri": "string",
          "name": "Ava Chen",
          "symbol": "string",
          "tokenAddress": "string",
          "valueInUsd": "string"
        }
      ],
      "endCursor": "string",
      "hasNext": true,
      "hasPrev": true,
      "netWorth": "string",
      "requestedTimestamp": "string",
      "resolvedTimestamp": "string",
      "startCursor": "string",
      "walletAddress": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].amount` | string |  |
| `data[].logoUri` | string |  |
| `data[].name` | string |  |
| `data[].symbol` | string |  |
| `data[].tokenAddress` | string |  |
| `data[].valueInUsd` | string |  |
| `endCursor` | string |  |
| `hasNext` | boolean |  |
| `hasPrev` | boolean |  |
| `netWorth` | string |  |
| `requestedTimestamp` | string |  |
| `resolvedTimestamp` | string |  |
| `startCursor` | string |  |
| `walletAddress` | string |  |

## Native endpoint

Through the native Chainstream API, this operation is `GET /v2/wallet/:chain/:walletAddress/net-worth-details` (base URL `https://api.chainstream.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-wallet-net-worth-details.md) for the provider-specific parameters and requirements.

