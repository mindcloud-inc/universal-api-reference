# SuperSend: List Teams

Retrieves teams from SuperSend.

```
POST https://connect.mindcloud.co/v2/universal/apps/superSend/actions/list-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperSend `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superSend/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superSend/actions/list-teams/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `limit` | number | no | Default: 50. Range: 1 to 100. |
| `offset` | number | no | Default: 0. Range: 0 to inf. |
| `search` | string | no | Search teams by name. |
| `all` | string | no | List all org teams (admin only) Allowed values: true, false. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "about": "string",
      "auto_placement_testing": true,
      "created_at": "2026-05-07T12:00:00.000Z",
      "domain": "string",
      "id": "string",
      "inbox_auto_tag_settings": {},
      "inbox_super_views": [
        {
          "filters": {
            "labels": [
              [
                "string"
              ]
            ],
            "lastMessageDirection": "string",
            "mood": "string",
            "statuses": [
              [
                "string"
              ]
            ]
          },
          "icon": "string",
          "id": "string",
          "name": "Ava Chen",
          "order": 1,
          "visible": true
        }
      ],
      "is_default": true,
      "logo": "string",
      "meeting_link": "https://example.com",
      "meeting_link_text": "https://example.com",
      "member_count": 1,
      "name": "Ava Chen",
      "notification_email": "ava@example.com",
      "notification_email_preferences": {
        "errorNotificationsEmail": true,
        "linkedinInboxActivityNotificationsEmail": true,
        "newInboxActivityNotificationsEmail": true,
        "outOfContactsNotificationsEmail": true,
        "successNotificationsEmail": true,
        "warmingNotificationsEmail": true
      },
      "organization": {
        "id": "string",
        "name": "Ava Chen"
      },
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `about` | string |  |
| `auto_placement_testing` | boolean |  |
| `created_at` | date |  |
| `domain` | string |  |
| `id` | string |  |
| `inbox_auto_tag_settings` | object |  |
| `inbox_super_views[].filters.labels[]` | array<string> |  |
| `inbox_super_views[].filters.lastMessageDirection` | string |  |
| `inbox_super_views[].filters.mood` | string |  |
| `inbox_super_views[].filters.statuses[]` | array<string> |  |
| `inbox_super_views[].icon` | string |  |
| `inbox_super_views[].id` | string |  |
| `inbox_super_views[].name` | string |  |
| `inbox_super_views[].order` | number |  |
| `inbox_super_views[].visible` | boolean |  |
| `is_default` | boolean |  |
| `logo` | string |  |
| `meeting_link` | string |  |
| `meeting_link_text` | string |  |
| `member_count` | number |  |
| `name` | string |  |
| `notification_email` | string |  |
| `notification_email_preferences.errorNotificationsEmail` | boolean |  |
| `notification_email_preferences.linkedinInboxActivityNotificationsEmail` | boolean |  |
| `notification_email_preferences.newInboxActivityNotificationsEmail` | boolean |  |
| `notification_email_preferences.outOfContactsNotificationsEmail` | boolean |  |
| `notification_email_preferences.successNotificationsEmail` | boolean |  |
| `notification_email_preferences.warmingNotificationsEmail` | boolean |  |
| `organization.id` | string |  |
| `organization.name` | string |  |
| `updated_at` | date |  |

## Native endpoint

Through the native SuperSend API, this operation is `GET /teams` (base URL `https://api.supersend.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-teams.md) for the provider-specific parameters and requirements.

