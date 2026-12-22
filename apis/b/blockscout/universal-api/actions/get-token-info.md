# Blockscout: Get Token Info

Retrieves details for a token from Blockscout.

```
POST https://connect.mindcloud.co/v2/universal/apps/blockscout/actions/get-token-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Blockscout `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blockscout/actions/get-token-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address_hash_param": "0x0b2C639c533813f4Aa9D7837CAf62653d097Ff85"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blockscout/actions/get-token-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address_hash_param": "0x0b2C639c533813f4Aa9D7837CAf62653d097Ff85"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chain_id` | string | no | Blockscout chain ID, for example 10 for Optimism. Default: `10`. |
| `address_hash_param` | string | yes | Token contract address. Default: `0x0b2C639c533813f4Aa9D7837CAf62653d097Ff85`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address_hash": "string",
      "holders_count": "string",
      "name": "Ava Chen",
      "symbol": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address_hash` | string |  |
| `holders_count` | string |  |
| `name` | string |  |
| `symbol` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Blockscout API, this operation is `GET /:chain_id/api/v2/tokens/:address_hash_param` (base URL `https://api.blockscout.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-token-info.md) for the provider-specific parameters and requirements.

