# Toodledo: List Collaborators

Retrieves collaborators from Toodledo.

```
POST https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/list-collaborators/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toodledo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/list-collaborators/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/list-collaborators/run', {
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
      "id": "string",
      "name": "Ava Chen",
      "reassignable": true,
      "sharable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Collaborator user ID. |
| `name` | string | Collaborator display name. |
| `reassignable` | boolean | Whether the collaborator can receive reassigned tasks. |
| `sharable` | boolean | Whether tasks can be shared with the collaborator. |

## Native endpoint

Through the native Toodledo API, this operation is `GET /account/collaborators.php` (base URL `https://api.toodledo.com/3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-collaborators.md) for the provider-specific parameters and requirements.

