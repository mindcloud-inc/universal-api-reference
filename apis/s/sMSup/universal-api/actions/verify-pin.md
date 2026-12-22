# SMSup: Verify PIN



```
POST https://connect.mindcloud.co/v2/universal/apps/sMSup/actions/verify-pin/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSup `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSup/actions/verify-pin/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "msisdn": "34666666111",
    "pin": "581365"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSup/actions/verify-pin/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "msisdn": "34666666111",
      "pin": "581365"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `msisdn` | string | yes | Mobile number that previously requested verification. Example: `34666666111`. |
| `pin` | string | yes | Verification PIN received by the user. Example: `581365`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "previouslyVerified": true,
      "triesRemaining": 1,
      "verified": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `previouslyVerified` | boolean |  |
| `triesRemaining` | number |  |
| `verified` | boolean |  |

## Native endpoint

Through the native SMSup API, this operation is `POST /api/2fa/verify` (base URL `https://api.gateway360.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-pin.md) for the provider-specific parameters and requirements.

