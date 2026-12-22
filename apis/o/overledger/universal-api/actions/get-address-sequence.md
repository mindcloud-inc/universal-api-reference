# Overledger: Get Address Sequence



```
POST https://connect.mindcloud.co/v2/universal/apps/overledger/actions/get-address-sequence/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Overledger `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/overledger/actions/get-address-sequence/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "addressId": "string",
    "location": {
      "network": "ethereum sepolia testnet",
      "technology": "ethereum"
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/overledger/actions/get-address-sequence/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "addressId": "string",
      "location": {"network":"ethereum sepolia testnet","technology":"ethereum"}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `addressId` | string | yes | Blockchain address whose sequence/nonce should be retrieved. |
| `location` | object | yes | Overledger location object with technology and network. Default: `{"network":"ethereum sepolia testnet","technology":"ethereum"}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "executionAddressSequenceSearchResponse": {},
      "preparationAddressSequenceSearchResponse": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `executionAddressSequenceSearchResponse` | object | Address sequence execution details. |
| `preparationAddressSequenceSearchResponse` | object | Preparation response metadata. |

## Native endpoint

Through the native Overledger API, this operation is `POST /v2/autoexecution/search/address/sequence/:addressId` (base URL `https://api.overledger.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-address-sequence.md) for the provider-specific parameters and requirements.

