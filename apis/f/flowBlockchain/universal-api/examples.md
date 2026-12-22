# Flow Blockchain Universal API Examples

These examples use the MindCloud API key and Flow Blockchain connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Call EVM Contract

Retrieves EVM contract call results from Flow Blockchain.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/call-evm-contract/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "params[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/call-evm-contract/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "params[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "jsonrpc": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

See the full [Call EVM Contract action reference](actions/call-evm-contract.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/flowBlockchain/latest/actions/call-evm-contract).

## Send EVM Raw Transaction

Submits a raw EVM transaction to Flow Blockchain.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/send-evm-raw-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "params[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/send-evm-raw-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "params[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "jsonrpc": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

See the full [Send EVM Raw Transaction action reference](actions/send-evm-raw-transaction.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/flowBlockchain/latest/actions/send-evm-raw-transaction).
