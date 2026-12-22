# Enrich.so: List Pending Invitations

Retrieves pending team invitations from Enrich.so.

```
POST https://connect.mindcloud.co/v2/universal/apps/enrich/actions/list-pending-invitations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Enrich.so `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/enrich/actions/list-pending-invitations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "team_example"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/enrich/actions/list-pending-invitations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "team_example"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | Enrich team ID. Default: `team_example`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "expiresAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "role": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Invitation creation timestamp. |
| `email` | string | Invitee email address. |
| `expiresAt` | date | Invitation expiration timestamp. |
| `id` | string | Invitation identifier. |
| `role` | string | Role assigned by the invitation. |
| `status` | string | Invitation status. |

## Native endpoint

Through the native Enrich.so API, this operation is `GET /teams/{teamId}/invitations` (base URL `https://dev.enrich.so/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pending-invitations.md) for the provider-specific parameters and requirements.

