# Infura Ethereum: Get Transaction Receipt

Retrieves a transaction receipt from Infura Ethereum.

```
POST https://connect.mindcloud.co/v2/universal/apps/infuraEthereum/actions/get-transaction-receipt/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Infura Ethereum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infuraEthereum/actions/get-transaction-receipt/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "params[0]": "0x714d09606652a43a4f47cf7f59b88659bdf54a4fa7eeb34a307fbc3671b46340"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/infuraEthereum/actions/get-transaction-receipt/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "params[0]": "0x714d09606652a43a4f47cf7f59b88659bdf54a4fa7eeb34a307fbc3671b46340"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params[0]` | string | yes | The transaction hash to inspect. Example: `0x714d09606652a43a4f47cf7f59b88659bdf54a4fa7eeb34a307fbc3671b46340`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blockHash": "string",
      "blockNumber": "string",
      "contractAddress": "string",
      "cumulativeGasUsed": "string",
      "effectiveGasPrice": "string",
      "from": "string",
      "gasUsed": "string",
      "logs": [
        {}
      ],
      "logsBloom": "string",
      "status": "string",
      "to": "string",
      "transactionHash": "string",
      "transactionIndex": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blockHash` | string | The block hash containing the transaction. |
| `blockNumber` | string | The block number as a hex quantity. |
| `contractAddress` | string | The created contract address when applicable. |
| `cumulativeGasUsed` | string | The cumulative gas used in the block as a hex quantity. |
| `effectiveGasPrice` | string | The effective gas price as a hex quantity. |
| `from` | string | The sender address. |
| `gasUsed` | string | The gas used by this transaction as a hex quantity. |
| `logs` | array<object> | The emitted log entries. |
| `logsBloom` | string | The bloom filter for the transaction logs. |
| `status` | string | The execution status as a hex quantity. |
| `to` | string | The recipient address. |
| `transactionHash` | string | The transaction hash. |
| `transactionIndex` | string | The transaction index in the block as a hex quantity. |
| `type` | string | The transaction type as a hex quantity. |

## Native endpoint

Through the native Infura Ethereum API, this operation is `POST /v3/:apiKey` (base URL `https://mainnet.infura.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transaction-receipt.md) for the provider-specific parameters and requirements.

