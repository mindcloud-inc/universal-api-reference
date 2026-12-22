# Discourse: Silence User

Silences an existing user in Discourse.

```
POST https://connect.mindcloud.co/v2/universal/apps/discourse/actions/silence-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discourse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discourse/actions/silence-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "silenced_till": "string",
    "reason": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discourse/actions/silence-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "silenced_till": "string",
      "reason": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | User id. |
| `post_action` | string | no | Optional moderation action to take on the user's posts. One of: `0`. |
| `silenced_till` | string | yes | Date/time until the user is silenced. |
| `reason` | string | yes | Silence reason. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `message` | string | no | Optional message sent with the silence. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "silence": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `silence` | object |  |

## Native endpoint

Through the native Discourse API, this operation is `PUT /admin/users/:id/silence.json` (base URL `https://mindcloud.discourse.group`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/silence-user.md) for the provider-specific parameters and requirements.

