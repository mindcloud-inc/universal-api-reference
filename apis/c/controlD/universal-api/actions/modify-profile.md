# Control D: Modify Profile

Updates a profile in Control D.

```
POST https://connect.mindcloud.co/v2/universal/apps/controlD/actions/modify-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Control D `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/controlD/actions/modify-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/controlD/actions/modify-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `profileId` | string | yes | Primary key (PK) of the profile |
| `name` | string | no | Rename profile to this name |
| `disableTtl` | number | no | Disable profile until specified unix timestamp. ttl = 0 disables previous deactivation. |
| `lockStatus` | number | no | Lock/unlock a profile from being edited. |
| `lockMessage` | string | no | Optional message to error our with when locked profile is modified |
| `password` | string | no | Account password when unlocking a profile |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Control D API returns.

## Native endpoint

Through the native Control D API, this operation is `PUT /profiles/:profileId` (base URL `https://api.controld.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/modify-profile.md) for the provider-specific parameters and requirements.

