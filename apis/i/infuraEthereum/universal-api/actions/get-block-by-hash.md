# Infura Ethereum: Get Block By Hash

Retrieves a block from Infura Ethereum by hash.

```
POST https://connect.mindcloud.co/v2/universal/apps/infuraEthereum/actions/get-block-by-hash/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Infura Ethereum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infuraEthereum/actions/get-block-by-hash/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "params[0]": "0x9fbe0dddf11177f92883a623873ff29e5d33c48b2d9ebdd110b4b962e1ad86ef",
    "params[1]": "false"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/infuraEthereum/actions/get-block-by-hash/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "params[0]": "0x9fbe0dddf11177f92883a623873ff29e5d33c48b2d9ebdd110b4b962e1ad86ef",
      "params[1]": "false"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params[0]` | string | yes | The block hash to retrieve. Example: `0x9fbe0dddf11177f92883a623873ff29e5d33c48b2d9ebdd110b4b962e1ad86ef`. |
| `params[1]` | boolean | yes | Whether to expand transactions to full objects instead of transaction hashes. Example: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseFeePerGas": "string",
      "gasLimit": "string",
      "gasUsed": "string",
      "hash": "string",
      "miner": "string",
      "number": "string",
      "parentHash": "string",
      "size": "string",
      "timestamp": "string",
      "transactions": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseFeePerGas` | string | The base fee per gas for the block as a hex quantity. |
| `gasLimit` | string | The block gas limit as a hex quantity. |
| `gasUsed` | string | The gas used in the block as a hex quantity. |
| `hash` | string | The block hash. |
| `miner` | string | The block beneficiary address. |
| `number` | string | The block number as a hex quantity. |
| `parentHash` | string | The parent block hash. |
| `size` | string | The block size as a hex quantity. |
| `timestamp` | string | The block timestamp as a hex quantity. |
| `transactions` | array<string> | The transaction hashes included in the block. |

## Native endpoint

Through the native Infura Ethereum API, this operation is `POST /v3/:apiKey` (base URL `https://mainnet.infura.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-block-by-hash.md) for the provider-specific parameters and requirements.

