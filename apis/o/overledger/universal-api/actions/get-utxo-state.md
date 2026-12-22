# Overledger: Get UTXO State



```
POST https://connect.mindcloud.co/v2/universal/apps/overledger/actions/get-utxo-state/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Overledger `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/overledger/actions/get-utxo-state/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "utxoId": "string",
    "location": {
      "network": "Testnet",
      "technology": "Bitcoin"
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/overledger/actions/get-utxo-state/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "utxoId": "string",
      "location": {"network":"Testnet","technology":"Bitcoin"}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `utxoId` | string | yes | UTXO identifier to inspect, for example transactionHash:index. |
| `location` | object | yes | Overledger location object with technology and network. Default: `{"network":"Testnet","technology":"Bitcoin"}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "executionUtxoSearchResponse": {},
      "preparationUtxoSearchResponse": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `executionUtxoSearchResponse` | object | UTXO execution details. |
| `preparationUtxoSearchResponse` | object | Preparation response metadata. |

## Native endpoint

Through the native Overledger API, this operation is `POST /v2/autoexecution/search/utxo/:utxoId` (base URL `https://api.overledger.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-utxo-state.md) for the provider-specific parameters and requirements.

