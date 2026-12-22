# Digit.ink: Get Issuer Profile



```
POST https://connect.mindcloud.co/v2/universal/apps/digitink/actions/get-issuer-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digit.ink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitink/actions/get-issuer-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitink/actions/get-issuer-profile/run', {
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
      "@context": [
        "string"
      ],
      "description": "string",
      "email": "ava@example.com",
      "id": "string",
      "image": "string",
      "name": "Ava Chen",
      "publicKey": [
        {}
      ],
      "revocationList": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@context` | array<string> |  |
| `description` | string |  |
| `email` | string |  |
| `id` | string |  |
| `image` | string |  |
| `name` | string |  |
| `publicKey` | array<object> |  |
| `revocationList` | string |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Digit.ink API, this operation is `GET /issuers/:issuerPubkey` (base URL `https://app.digit.ink/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-issuer-profile.md) for the provider-specific parameters and requirements.

