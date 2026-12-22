# Torque: Get Top Gaining Tokens



```
POST https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-top-gaining-tokens/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Torque `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-top-gaining-tokens/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-top-gaining-tokens/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | yes | Wallet address. Torque's live endpoint currently requires address for this route. |
| `chain` | string | no |  |
| `limit` | number | no | Maximum number of records to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "decimals": 1,
      "logo": "string",
      "name": "Ava Chen",
      "possible_spam": true,
      "result": [
        {}
      ],
      "symbol": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `decimals` | number |  |
| `logo` | string |  |
| `name` | string |  |
| `possible_spam` | boolean |  |
| `result` | array<object> |  |
| `symbol` | string |  |

## Native endpoint

Through the native Torque API, this operation is `GET /moralis/token-top-gainers` (base URL `https://app.torque.fi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-top-gaining-tokens.md) for the provider-specific parameters and requirements.

