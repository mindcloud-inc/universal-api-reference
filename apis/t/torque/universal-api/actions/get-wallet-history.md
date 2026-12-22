# Torque: Get Wallet History



```
POST https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-wallet-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Torque `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-wallet-history/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-wallet-history/run', {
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
| `address` | string | yes | Wallet address to query. |
| `chain` | string | no |  |
| `limit` | number | no | Maximum number of records to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cursor": "string",
      "limit": 1,
      "page": 1,
      "page_size": 1,
      "result": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cursor` | string |  |
| `limit` | number |  |
| `page` | number |  |
| `page_size` | number |  |
| `result` | array<object> |  |

## Native endpoint

Through the native Torque API, this operation is `GET /moralis/wallet-history` (base URL `https://app.torque.fi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-wallet-history.md) for the provider-specific parameters and requirements.

