# PassKit Membership: List Programs

Retrieves membership programs from PassKit Membership.

```
POST https://connect.mindcloud.co/v2/universal/apps/passKitMembership/actions/list-programs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PassKit Membership `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passKitMembership/actions/list-programs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/passKitMembership/actions/list-programs/run', {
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
      "created": "string",
      "id": "string",
      "localizedName": "Ava Chen",
      "name": "Ava Chen",
      "passTypeIdentifier": "string",
      "profileImageSettings": "string",
      "status": [
        "string"
      ],
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string | Program creation timestamp. |
| `id` | string | PassKit membership program identifier. |
| `localizedName` | string |  |
| `name` | string | Program name. |
| `passTypeIdentifier` | string |  |
| `profileImageSettings` | string |  |
| `status` | array<string> | Program/project status flags. |
| `updated` | string |  |

## Native endpoint

Through the native PassKit Membership API, this operation is `POST /members/programs/list` (base URL `https://api.pub2.passkit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-programs.md) for the provider-specific parameters and requirements.

