# Landbot: List Channels

Retrieves channels from Landbot.

```
POST https://connect.mindcloud.co/v2/universal/apps/landbot/actions/list-channels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Landbot `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/landbot/actions/list-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/landbot/actions/list-channels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `type` | string | no | Filter channels by type. |
| `active` | boolean | no | Filter channels by active status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "chats": 1,
      "createdAt": 1,
      "hooks": [
        "string"
      ],
      "hsm": 1,
      "id": 1,
      "name": "Ava Chen",
      "token": "string",
      "type": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `chats` | number |  |
| `createdAt` | number |  |
| `hooks[]` | string |  |
| `hsm` | number |  |
| `id` | number |  |
| `name` | string |  |
| `token` | string |  |
| `type` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Landbot API, this operation is `GET /v1/channels/` (base URL `https://api.landbot.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-channels.md) for the provider-specific parameters and requirements.

