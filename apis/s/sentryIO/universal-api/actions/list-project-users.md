# Sentry IO: List Project Users

Retrieves users from a Sentry IO project.

```
POST https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/list-project-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sentry IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/list-project-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationIdOrSlug": "my-org",
    "projectIdOrSlug": "my-project"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/list-project-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationIdOrSlug": "my-org",
      "projectIdOrSlug": "my-project"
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
| `projectIdOrSlug` | string | yes | The Sentry project ID or slug. Example: `my-project`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatarUrl": "https://example.com",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "hash": "string",
      "id": "string",
      "identifier": "string",
      "ipAddress": "string",
      "name": "Ava Chen",
      "tagValue": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarUrl` | string | Avatar URL. |
| `dateCreated` | date | User creation timestamp, when present. |
| `email` | string | User email address. |
| `hash` | string | Sentry user hash. |
| `id` | string | User identifier, when Sentry provides one. |
| `identifier` | string | Sentry user identifier. |
| `ipAddress` | string | User IP address, when present. |
| `name` | string | User display name. |
| `tagValue` | string | Sentry user tag value. |
| `username` | string | Username. |

## Native endpoint

Through the native Sentry IO API, this operation is `GET /projects/:organization_id_or_slug/:project_id_or_slug/users/` (base URL `https://sentry.io/api/0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-users.md) for the provider-specific parameters and requirements.

