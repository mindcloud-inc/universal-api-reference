# Engage: Update Subscriber Status

Updates a user's subscription status for an Engage list.

```
POST https://connect.mindcloud.co/v2/universal/apps/engage/actions/update-subscriber-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Engage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/engage/actions/update-subscriber-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "subscribed": true,
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/engage/actions/update-subscriber-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "subscribed": true,
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Engage list ID. |
| `subscribed` | boolean | yes | Set to true to subscribe or false to unsubscribe the user. |
| `uid` | string | yes | The subscriber user ID from your application. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "subscribed": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `subscribed` | boolean | Whether the subscriber remains subscribed to the list. |

## Native endpoint

Through the native Engage API, this operation is `PUT /lists/:id/subscribers/:uid` (base URL `https://api.engage.so/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-subscriber-status.md) for the provider-specific parameters and requirements.

