# JmpTo: Assign Item to Channel

Assigns an item to a channel in JmpTo.

```
POST https://connect.mindcloud.co/v2/universal/apps/jmpTo/actions/assign-item-to-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JmpTo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jmpTo/actions/assign-item-to-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": 1,
    "type": "string",
    "itemId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jmpTo/actions/assign-item-to-channel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": 1,
      "type": "string",
      "itemId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | number | yes | Channel ID to assign the item to. |
| `type` | string | yes | Item type to assign to the channel. |
| `itemId` | number | yes | Item ID to assign to the channel. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": 1,
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | number | Provider success/error code. |
| `message` | string | Assignment result message. |

## Native endpoint

Through the native JmpTo API, this operation is `POST /channel/:channelid/assign/:type/:itemid` (base URL `https://jmpto.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/assign-item-to-channel.md) for the provider-specific parameters and requirements.

