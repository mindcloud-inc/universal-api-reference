# Flow Blockchain: Execute Cadence Script

Executes a Cadence script on Flow Blockchain.

```
POST https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/execute-cadence-script/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flow Blockchain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/execute-cadence-script/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "script": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/execute-cadence-script/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "script": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `arguments[]` | array<string> | no | Cadence arguments encoded as Base64 JSON-Cadence values. |
| `blockHeight` | string | no | Optional block height to execute the script against. Incompatible with block ID. |
| `blockId` | string | no | Optional block ID to execute the script against. |
| `script` | string | yes | Base64-encoded Cadence script to execute. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "type": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `type` | string | Cadence value type. |
| `value` | string | Cadence value payload. |

## Native endpoint

Through the native Flow Blockchain API, this operation is `POST /scripts` (base URL `https://rest-mainnet.onflow.org/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/execute-cadence-script.md) for the provider-specific parameters and requirements.

