# PostHog: List Activity Log

Retrieves activity log entries from a PostHog project.

```
POST https://connect.mindcloud.co/v2/universal/apps/postHog/actions/list-activity-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PostHog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postHog/actions/list-activity-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postHog/actions/list-activity-log/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project_id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activity": "string",
      "createdAt": "string",
      "detail": {
        "changes": [
          {
            "action": "string",
            "after": {},
            "before": {},
            "field": "string",
            "type": "string"
          }
        ],
        "context": {},
        "name": "Ava Chen",
        "shortId": "string",
        "trigger": {},
        "type": "string"
      },
      "id": "string",
      "isSystem": true,
      "itemId": "string",
      "organizationId": "string",
      "scope": "string",
      "unread": true,
      "user": {
        "distinctId": "string",
        "email": "ava@example.com",
        "firstName": "Ava",
        "hedgehogConfig": {},
        "id": 1,
        "isEmailVerified": true,
        "lastName": "Chen",
        "roleAtOrganization": "string",
        "uuid": "string"
      },
      "wasImpersonated": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activity` | string |  |
| `createdAt` | string |  |
| `detail.changes[].action` | string |  |
| `detail.changes[].after` | object |  |
| `detail.changes[].before` | object |  |
| `detail.changes[].field` | string |  |
| `detail.changes[].type` | string |  |
| `detail.context` | object |  |
| `detail.name` | string |  |
| `detail.shortId` | string |  |
| `detail.trigger` | object |  |
| `detail.type` | string |  |
| `id` | string |  |
| `isSystem` | boolean |  |
| `itemId` | string |  |
| `organizationId` | string |  |
| `scope` | string |  |
| `unread` | boolean |  |
| `user.distinctId` | string |  |
| `user.email` | string |  |
| `user.firstName` | string |  |
| `user.hedgehogConfig` | object |  |
| `user.id` | number |  |
| `user.isEmailVerified` | boolean |  |
| `user.lastName` | string |  |
| `user.roleAtOrganization` | string |  |
| `user.uuid` | string |  |
| `wasImpersonated` | boolean |  |

## Native endpoint

Through the native PostHog API, this operation is `GET /projects/:projectId/activity_log/` (base URL `https://us.posthog.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-activity-log.md) for the provider-specific parameters and requirements.

