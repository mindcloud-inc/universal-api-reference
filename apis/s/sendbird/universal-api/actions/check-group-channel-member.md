# Sendbird: Check Group Channel Member



```
POST https://connect.mindcloud.co/v2/universal/apps/sendbird/actions/check-group-channel-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendbird `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendbird/actions/check-group-channel-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelUrl": "https://example.com",
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendbird/actions/check-group-channel-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelUrl": "https://example.com",
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelUrl` | string | yes | The group channel URL. |
| `userId` | string | yes | The user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isActive": true,
      "nickname": "Ava Chen",
      "profileUrl": "https://example.com",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isActive` | boolean |  |
| `nickname` | string |  |
| `profileUrl` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native Sendbird API, this operation is `GET /group_channels/:channelUrl/members/:userId` (base URL `https://api-{{credentials.applicationId}}.sendbird.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-group-channel-member.md) for the provider-specific parameters and requirements.

