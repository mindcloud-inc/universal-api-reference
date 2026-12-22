# Skyfire: Introspect Token

Retrieves token details from Skyfire.

```
POST https://connect.mindcloud.co/v2/universal/apps/skyfire/actions/introspect-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Skyfire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skyfire/actions/introspect-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "token": "eyJhbGciOi..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/skyfire/actions/introspect-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "token": "eyJhbGciOi..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `token` | string | yes | The complete JWT string as issued to the buyer, not a tokenId. Can be of any token type: kya, pay, or kya-pay. Example: `eyJhbGciOi...`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chargeableUntil": 1,
      "expiresAt": 1,
      "isValid": true,
      "remainingBalance": "string",
      "validationError": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chargeableUntil` | number |  |
| `expiresAt` | number |  |
| `isValid` | boolean |  |
| `remainingBalance` | string |  |
| `validationError` | string |  |

## Native endpoint

Through the native Skyfire API, this operation is `POST /tokens/introspect` (base URL `https://api.skyfire.xyz/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/introspect-token.md) for the provider-specific parameters and requirements.

