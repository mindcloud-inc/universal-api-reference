# Reamaze: Get Channel



```
POST https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/get-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reamaze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/get-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/get-channel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes | Path parameter for slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "brand": {},
      "channel": 1,
      "createdAt": "string",
      "email": "ava@example.com",
      "lastVerified": "string",
      "name": "Ava Chen",
      "replyFromOrigin": true,
      "settingsReplyFromName": "Ava Chen",
      "settingsSignature": "string",
      "slug": "string",
      "spamFilterEnabled": true,
      "updatedAt": "string",
      "verificationEmail": "ava@example.com",
      "verified": true,
      "visibility": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `brand` | object |  |
| `channel` | number |  |
| `createdAt` | string |  |
| `email` | string |  |
| `lastVerified` | string |  |
| `name` | string |  |
| `replyFromOrigin` | boolean |  |
| `settingsReplyFromName` | string |  |
| `settingsSignature` | string |  |
| `slug` | string |  |
| `spamFilterEnabled` | boolean |  |
| `updatedAt` | string |  |
| `verificationEmail` | string |  |
| `verified` | boolean |  |
| `visibility` | number |  |

## Native endpoint

Through the native Reamaze API, this operation is `GET /channels/:slug` (base URL `https://{{credentials.brand}}.reamaze.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-channel.md) for the provider-specific parameters and requirements.

