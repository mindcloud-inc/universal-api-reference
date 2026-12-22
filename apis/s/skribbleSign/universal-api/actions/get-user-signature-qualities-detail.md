# Skribble Sign: Get User Signature Qualities Detail

Retrieves detailed user signature qualities from Skribble Sign.

```
POST https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/get-user-signature-qualities-detail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Skribble Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/get-user-signature-qualities-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "{{credentials.username}}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/get-user-signature-qualities-detail/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "{{credentials.username}}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | yes | The Skribble username to inspect. Default: `{{credentials.username}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aes": {},
      "aes_minimal": {},
      "demo": {},
      "qes": {},
      "seal": {},
      "ses": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aes` | object | Detailed AES availability bucket. |
| `aes_minimal` | object | Detailed AES minimal availability bucket. |
| `demo` | object | Demo signature quality details. |
| `qes` | object | Detailed QES availability bucket. |
| `seal` | object | Seal quality details. |
| `ses` | object | Detailed SES availability bucket. |

## Native endpoint

Through the native Skribble Sign API, this operation is `GET /v2/user/signature-qualities-detail` (base URL `https://api.skribble.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-signature-qualities-detail.md) for the provider-specific parameters and requirements.

