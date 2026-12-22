# Sentry IO: Retrieve Organization Member

Retrieves an organization member from Sentry IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/retrieve-organization-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sentry IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/retrieve-organization-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationIdOrSlug": "my-org",
    "memberId": "57377908164"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/retrieve-organization-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationIdOrSlug": "my-org",
      "memberId": "57377908164"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationIdOrSlug` | string | yes | The Sentry organization ID or slug. Example: `my-org`. |
| `memberId` | string | yes | The organization member ID. Example: `57377908164`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen",
      "role": "string",
      "teams": [
        {}
      ],
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Member email address. |
| `id` | string | Member identifier. |
| `name` | string | Member display name. |
| `role` | string | Organization role. |
| `teams` | array<object> | Teams for the member. |
| `user` | object | Linked user object. |

## Native endpoint

Through the native Sentry IO API, this operation is `GET /organizations/:organization_id_or_slug/members/:member_id/` (base URL `https://sentry.io/api/0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-organization-member.md) for the provider-specific parameters and requirements.

