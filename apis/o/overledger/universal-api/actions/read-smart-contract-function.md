# Overledger: Read Smart Contract Function



```
POST https://connect.mindcloud.co/v2/universal/apps/overledger/actions/read-smart-contract-function/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Overledger `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/overledger/actions/read-smart-contract-function/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "location": {
      "network": "ethereum sepolia testnet",
      "technology": "ethereum"
    },
    "functionName": "Ava Chen",
    "smartContractId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/overledger/actions/read-smart-contract-function/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "location": {"network":"ethereum sepolia testnet","technology":"ethereum"},
      "functionName": "Ava Chen",
      "smartContractId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `location` | object | yes | Overledger location object with technology and network. Default: `{"network":"ethereum sepolia testnet","technology":"ethereum"}`. |
| `functionName` | string | yes | Smart contract read function name. |
| `smartContractId` | string | yes | Smart contract identifier/address. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inputParameters[]` | array<object> | no | Optional array of smart contract input parameter objects with type and value. |
| `outputParameters[]` | array<object> | no | Optional array of smart contract output parameter objects with type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "functionName": "Ava Chen",
      "location": {},
      "outputParameters": [
        {}
      ],
      "smartContractId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `functionName` | string | Read function name. |
| `location` | object | Blockchain location. |
| `outputParameters` | array<object> | Returned output parameters. |
| `smartContractId` | string | Smart contract identifier. |

## Native endpoint

Through the native Overledger API, this operation is `POST /api/smart-contracts/read` (base URL `https://api.overledger.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/read-smart-contract-function.md) for the provider-specific parameters and requirements.

