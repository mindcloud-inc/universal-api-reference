# Pumble: Get Current User

Retrieves current user details from Pumble.

```
POST https://connect.mindcloud.co/v2/universal/apps/pumble/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pumble `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pumble/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pumble/actions/get-current-user/run', {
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
      "activeUntil": 1,
      "automaticallyTimeZone": true,
      "avatar": {
        "fullPath": "string",
        "scaledPath": "string"
      },
      "email": "ava@example.com",
      "id": "string",
      "isAddonBot": true,
      "isPumbleBot": true,
      "name": "Ava Chen",
      "phone": "string",
      "role": "string",
      "status": "string",
      "timeZoneId": "string",
      "title": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeUntil` | number |  |
| `automaticallyTimeZone` | boolean |  |
| `avatar.fullPath` | string |  |
| `avatar.scaledPath` | string |  |
| `email` | string |  |
| `id` | string |  |
| `isAddonBot` | boolean |  |
| `isPumbleBot` | boolean |  |
| `name` | string |  |
| `phone` | string |  |
| `role` | string |  |
| `status` | string |  |
| `timeZoneId` | string |  |
| `title` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Pumble API, this operation is `GET /myInfo` (base URL `https://pumble-api-keys.addons.marketplace.cake.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

