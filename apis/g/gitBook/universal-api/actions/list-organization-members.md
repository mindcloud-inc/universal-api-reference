# GitBook: List Organization Members

Retrieves members from a GitBook organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/gitBook/actions/list-organization-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GitBook `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gitBook/actions/list-organization-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gitBook/actions/list-organization-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes |  |
| `role` | string | no |  |
| `search` | string | no |  |
| `sort` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "disabled": true,
      "id": "string",
      "joinedAt": "2026-05-07T12:00:00.000Z",
      "lastSeenAt": "2026-05-07T12:00:00.000Z",
      "object": "string",
      "role": "string",
      "spaces": 1,
      "sso": true,
      "teams": 1,
      "user": {
        "displayName": "Ava Chen",
        "email": "ava@example.com",
        "id": "string",
        "photoURL": "https://example.com",
        "urls": {
          "location": "https://example.com"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `disabled` | boolean |  |
| `id` | string |  |
| `joinedAt` | date |  |
| `lastSeenAt` | date |  |
| `object` | string |  |
| `role` | string |  |
| `spaces` | number |  |
| `sso` | boolean |  |
| `teams` | number |  |
| `user.displayName` | string |  |
| `user.email` | string |  |
| `user.id` | string |  |
| `user.photoURL` | string |  |
| `user.urls.location` | string |  |

## Native endpoint

Through the native GitBook API, this operation is `GET /orgs/:organizationId/members` (base URL `https://api.gitbook.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-organization-members.md) for the provider-specific parameters and requirements.

