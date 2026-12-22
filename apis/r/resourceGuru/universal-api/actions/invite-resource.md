# Resource Guru: Invite Resource

Invites a resource in Resource Guru.

```
POST https://connect.mindcloud.co/v2/universal/apps/resourceGuru/actions/invite-resource/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Resource Guru `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/resourceGuru/actions/invite-resource/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "900584"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/resourceGuru/actions/invite-resource/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "900584"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Resource ID. Default: `900584`. Example: `900584`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Invited resource ID. |
| `message` | string | Invitation response message. |
| `status` | string | Invitation status. |

## Native endpoint

Through the native Resource Guru API, this operation is `POST /resources/:id/invite` (base URL `https://api.resourceguruapp.com/v1/{{credentials.accountId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/invite-resource.md) for the provider-specific parameters and requirements.

