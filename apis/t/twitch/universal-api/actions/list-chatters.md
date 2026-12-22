# Twitch: List Chatters

Retrieves channel chatter records from Twitch.

```
POST https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-chatters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twitch `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-chatters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "broadcasterId": "string",
    "moderatorId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-chatters/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "broadcasterId": "string",
      "moderatorId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `broadcasterId` | string | yes | ID of the broadcaster whose chatters you want to list. |
| `moderatorId` | string | yes | ID of the moderator or broadcaster making the request. Must match the user in the OAuth token. |
| `limit` | number | no | Maximum number of chatters to return. Minimum 1, maximum 1,000. |
| `cursor` | string | no | Cursor for forward pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "userId": "string",
          "userLogin": "string",
          "userName": "Ava Chen"
        }
      ],
      "pagination": {
        "cursor": "string"
      },
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Chatter rows. |
| `data[].userId` | string | Chatter user identifier. |
| `data[].userLogin` | string | Chatter login name. |
| `data[].userName` | string | Chatter display name. |
| `pagination` | object | Pagination cursor payload. |
| `pagination.cursor` | string | Cursor for the next page of results. |
| `total` | number | Total number of connected chatters. |

## Native endpoint

Through the native Twitch API, this operation is `GET /chat/chatters` (base URL `https://api.twitch.tv/helix`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-chatters.md) for the provider-specific parameters and requirements.

