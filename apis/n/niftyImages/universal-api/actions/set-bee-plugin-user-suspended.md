# NiftyImages: Set Bee Plugin User Suspended

Updates a Bee Plugin user suspension in NiftyImages.

```
POST https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/set-bee-plugin-user-suspended/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NiftyImages `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/set-bee-plugin-user-suspended/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pluginKey": "string",
    "user": "string",
    "suspended": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/set-bee-plugin-user-suspended/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pluginKey": "string",
      "user": "string",
      "suspended": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pluginKey` | string | yes | Bee Plugin key. |
| `user` | string | yes | User identifier. |
| `suspended` | boolean | yes | Set to true to suspend the user, or false to unsuspend the user. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native NiftyImages API returns.

## Native endpoint

Through the native NiftyImages API, this operation is `PUT /BeePlugin/:pluginKey/Users/:user` (base URL `https://api.niftyimages.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-bee-plugin-user-suspended.md) for the provider-specific parameters and requirements.

