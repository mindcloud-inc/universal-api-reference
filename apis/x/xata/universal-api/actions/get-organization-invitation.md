# Xata: Get details of a specific invitation



```
POST https://connect.mindcloud.co/v2/universal/apps/xata/actions/get-organization-invitation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xata `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xata/actions/get-organization-invitation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationID": "string",
    "invitationID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xata/actions/get-organization-invitation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationID": "string",
      "invitationID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationID` | string | yes | Unique identifier for a specific organization |
| `invitationID` | string | yes | Unique identifier for an invitation |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "expires_at": "2026-05-07T12:00:00.000Z",
      "first_name": "Ava",
      "id": "string",
      "invite_link": "https://example.com",
      "last_name": "Chen",
      "organization_id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | Timestamp when the invitation was created |
| `email` | string | Email address of the invited user |
| `expires_at` | date | Timestamp when the invitation expires |
| `first_name` | string | First name of the invited user |
| `id` | string | Unique identifier for the invitation |
| `invite_link` | string | URL link to accept the invitation |
| `last_name` | string | Last name of the invited user |
| `organization_id` | string | ID of the organization the invitation is for |
| `status` | string | Current status of the invitation |

## Native endpoint

Through the native Xata API, this operation is `GET /organizations/:organizationID/invitations/:invitationID` (base URL `https://api.xata.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-invitation.md) for the provider-specific parameters and requirements.

