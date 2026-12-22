# 1Shot: List Contract Methods

Retrieves contract method endpoints from 1Shot API.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/list-contract-methods/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 1Shot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/list-contract-methods/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "businessId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/list-contract-methods/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "businessId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `businessId` | string | yes | The internal UUID of the business. |
| `chainId` | number | no |  |
| `name` | string | no |  |
| `status` | string | no |  |
| `contractAddress` | string | no |  |
| `promptId` | string | no |  |
| `methodType` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "businessId": "string",
      "callbackUrl": "https://example.com",
      "chainId": 1,
      "contractAddress": "string",
      "created": 1,
      "deleted": true,
      "description": "string",
      "functionName": "Ava Chen",
      "id": "string",
      "inputs": [
        {
          "index": 1,
          "name": "Ava Chen",
          "type": "string"
        }
      ],
      "name": "Ava Chen",
      "promptId": "string",
      "publicKey": "string",
      "stateMutability": "string",
      "updated": 1,
      "walletId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `businessId` | string |  |
| `callbackUrl` | string |  |
| `chainId` | number |  |
| `contractAddress` | string |  |
| `created` | number |  |
| `deleted` | boolean |  |
| `description` | string |  |
| `functionName` | string |  |
| `id` | string |  |
| `inputs[].index` | number |  |
| `inputs[].name` | string |  |
| `inputs[].type` | string |  |
| `name` | string |  |
| `promptId` | string |  |
| `publicKey` | string |  |
| `stateMutability` | string |  |
| `updated` | number |  |
| `walletId` | string |  |

## Native endpoint

Through the native 1Shot API, this operation is `GET /business/:businessId/methods` (base URL `https://api.1shotapi.com/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contract-methods.md) for the provider-specific parameters and requirements.

