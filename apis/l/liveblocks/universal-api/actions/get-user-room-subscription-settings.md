# Liveblocks: Get User Room Subscription Settings

Retrieves user room subscription settings from Liveblocks.

```
POST https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/get-user-room-subscription-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Liveblocks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/get-user-room-subscription-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/get-user-room-subscription-settings/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | no | ID of the user. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Room subscription settings for the user. |

## Native endpoint

Through the native Liveblocks API, this operation is `GET /users/:userId/room-subscription-settings` (base URL `https://api.liveblocks.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-room-subscription-settings.md) for the provider-specific parameters and requirements.

