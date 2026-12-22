# Ragic: Get Webhook Public Key As String

Retrieves the Ragic webhook public key as a string.

```
POST https://connect.mindcloud.co/v2/universal/apps/ragic/actions/get-webhook-public-key-as-string/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ragic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ragic/actions/get-webhook-public-key-as-string/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ragic/actions/get-webhook-public-key-as-string/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "publicKey": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | HTTP-like response code in the payload. |
| `publicKey` | string | Webhook public key as a base64-encoded string. |
| `status` | string | Ragic response status. |

## Native endpoint

Through the native Ragic API, this operation is `GET {{credentials.serverUrl}}/api/http/getWebhookSignaturePublicKey.jsp` (base URL `{{credentials.serverUrl}}/mindcloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook-public-key-as-string.md) for the provider-specific parameters and requirements.

