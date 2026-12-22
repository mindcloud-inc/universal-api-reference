# Ragic: Get Webhook Public Key As PEM

Retrieves the Ragic webhook public key as PEM.

```
POST https://connect.mindcloud.co/v2/universal/apps/ragic/actions/get-webhook-public-key-as-pem/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ragic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ragic/actions/get-webhook-public-key-as-pem/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ragic/actions/get-webhook-public-key-as-pem/run', {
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
      "pem": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pem` | string | Webhook public key in PEM format, including the BEGIN and END PUBLIC KEY lines. |

## Native endpoint

Through the native Ragic API, this operation is `GET {{credentials.serverUrl}}/api/http/getWebhookSignaturePublicKey.jsp` (base URL `{{credentials.serverUrl}}/mindcloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-webhook-public-key-as-pem.md) for the provider-specific parameters and requirements.

