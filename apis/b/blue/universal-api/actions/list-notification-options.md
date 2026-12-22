# Blue: List Notification Options

Retrieves available notification options from Blue.

```
POST https://connect.mindcloud.co/v2/universal/apps/blue/actions/list-notification-options/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Blue `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blue/actions/list-notification-options/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blue/actions/list-notification-options/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "allowEmail": true,
      "allowPush": true,
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowEmail` | boolean |  |
| `allowPush` | boolean |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `uid` | string |  |

## Native endpoint

Through the native Blue API, this operation is `POST /graphql` (base URL `https://api.blue.cc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-notification-options.md) for the provider-specific parameters and requirements.

