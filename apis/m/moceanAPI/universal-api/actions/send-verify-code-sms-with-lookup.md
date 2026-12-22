# Mocean API: Send Verify Code SMS With Lookup



```
POST https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/send-verify-code-sms-with-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mocean API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/send-verify-code-sms-with-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "brand": "string",
    "recipient": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moceanAPI/actions/send-verify-code-sms-with-lookup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "brand": "string",
      "recipient": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `brand` | string | yes | Brand or application name for the verification message. |
| `recipient` | string | yes | Recipient phone number with country code. |
| `sender` | string | no | Optional sender ID for the verification SMS. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countryCode": "string",
      "error": "string",
      "networkCode": "string",
      "requestId": "string",
      "status": 1,
      "to": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countryCode` | string |  |
| `error` | string |  |
| `networkCode` | string |  |
| `requestId` | string |  |
| `status` | number |  |
| `to` | string |  |

## Native endpoint

Through the native Mocean API API, this operation is `POST /rest/2/verify/req/sms?mocean-resp-format=json&mocean-request-nl=1` (base URL `https://rest.moceanapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-verify-code-sms-with-lookup.md) for the provider-specific parameters and requirements.

