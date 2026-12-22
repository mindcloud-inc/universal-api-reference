# FraudLabs Pro: Get Verification Result

Retrieves an SMS verification result from FraudLabs Pro.

```
POST https://connect.mindcloud.co/v2/universal/apps/fraudLabsPro/actions/get-verification-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FraudLabs Pro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fraudLabsPro/actions/get-verification-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tran_id": "string",
    "otp": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fraudLabsPro/actions/get-verification-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tran_id": "string",
      "otp": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tran_id` | string | yes | The transaction id returned by Send SMS Verification. |
| `otp` | string | yes | The one-time password received by the user. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | string |  |

## Native endpoint

Through the native FraudLabs Pro API, this operation is `GET v2/verification/result` (base URL `https://api.fraudlabspro.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-verification-result.md) for the provider-specific parameters and requirements.

