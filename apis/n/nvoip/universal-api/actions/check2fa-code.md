# Nvoip: Check 2FA Code



```
POST https://connect.mindcloud.co/v2/universal/apps/nvoip/actions/check2fa-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nvoip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nvoip/actions/check2fa-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pin": "string",
    "token2fa": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nvoip/actions/check2fa-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pin": "string",
      "token2fa": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pin` | string | yes | Verification PIN received by the user. |
| `token2fa` | string | yes | Token returned by the Send 2FA Code action. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Provider error or validation message returned by Nvoip. |
| `status` | string | Validation status returned by Nvoip when the 2FA code is checked. |

## Native endpoint

Through the native Nvoip API, this operation is `GET /check/2fa` (base URL `https://api.nvoip.com.br/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check2fa-code.md) for the provider-specific parameters and requirements.

