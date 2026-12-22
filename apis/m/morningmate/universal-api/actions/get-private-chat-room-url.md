# Morningmate: Get Private Chat Room URL

Retrieves a private chat room URL from Morningmate.

```
POST https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/get-private-chat-room-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Morningmate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/get-private-chat-room-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "registerId": "apps@mindcloud.co",
    "receiverId": "colleague@company.name"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/get-private-chat-room-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "registerId": "apps@mindcloud.co",
      "receiverId": "colleague@company.name"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `registerId` | string | yes | Morningmate author user ID Example: `apps@mindcloud.co`. |
| `receiverId` | string | yes | Morningmate receiver user ID Example: `colleague@company.name`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "launcherUrl": "https://example.com",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `launcherUrl` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Morningmate API, this operation is `GET /v1/chats/urls` (base URL `https://api.morningmate.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-private-chat-room-url.md) for the provider-specific parameters and requirements.

