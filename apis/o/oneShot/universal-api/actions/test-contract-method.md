# 1Shot: Test Contract Method

Tests a contract method endpoint in 1Shot API.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/test-contract-method/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 1Shot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/test-contract-method/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contractMethodId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/test-contract-method/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contractMethodId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contractMethodId` | string | yes |  |
| `params` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": {
        "code": "string",
        "decodedData": {
          "args": [
            "string"
          ],
          "name": "Ava Chen",
          "selector": "string"
        },
        "message": "string",
        "reason": "string",
        "revert": {
          "name": "Ava Chen",
          "signature": "string"
        },
        "transaction": {
          "data": "string",
          "from": "string",
          "to": "string"
        }
      },
      "result": {},
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error.code` | string |  |
| `error.decodedData.args[]` | string |  |
| `error.decodedData.name` | string |  |
| `error.decodedData.selector` | string |  |
| `error.message` | string |  |
| `error.reason` | string |  |
| `error.revert.name` | string |  |
| `error.revert.signature` | string |  |
| `error.transaction.data` | string |  |
| `error.transaction.from` | string |  |
| `error.transaction.to` | string |  |
| `result` | object |  |
| `success` | boolean |  |

## Native endpoint

Through the native 1Shot API, this operation is `POST /methods/:contractMethodId/test` (base URL `https://api.1shotapi.com/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/test-contract-method.md) for the provider-specific parameters and requirements.

