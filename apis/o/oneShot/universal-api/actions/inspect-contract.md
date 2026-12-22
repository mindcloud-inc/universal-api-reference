# 1Shot: Inspect Contract

Retrieves contract details from 1Shot API.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/inspect-contract/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 1Shot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/inspect-contract/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chainId": "string",
    "contractAddress": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/inspect-contract/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chainId": "string",
      "contractAddress": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chainId` | string | yes | The chain identifier. |
| `contractAddress` | string | yes | The contract address to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "eip7702ImplementationAddress": "string",
      "isContract": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `eip7702ImplementationAddress` | string |  |
| `isContract` | boolean |  |

## Native endpoint

Through the native 1Shot API, this operation is `GET /chains/:chainId/contracts/:contractAddress` (base URL `https://api.1shotapi.com/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/inspect-contract.md) for the provider-specific parameters and requirements.

