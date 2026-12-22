# <img src="https://images.mindcloud.co/apps/icons/journyio_1773939923605.png" alt="Journy.io logo" width="28" height="28"> Journy.io: Universal API

Sync users, accounts, and events with Journy.io

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/journyio/latest
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.journy.io
- **Vendor API docs:** https://developers.journy.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate API Key](actions/validate-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/journyio/actions/validate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Account](actions/create-or-update-account.md) | update |  |
| [Delete Account](actions/delete-account.md) | delete |  |

### Account Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Add Users to Account](actions/add-users-to-account.md) | update |  |
| [Remove Users from Account](actions/remove-users-from-account.md) | delete |  |

### Account Property

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Properties](actions/list-account-properties.md) | read |  |

### Account Segment

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Segments](actions/list-account-segments.md) | read |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read |  |
| [Track Event](actions/track-event.md) | create |  |

### Tracking Snippet

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tracking Snippet](actions/get-tracking-snippet.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update User](actions/create-or-update-user.md) | update |  |
| [Delete User](actions/delete-user.md) | delete |  |

### User Property

| Action | Operation | Description |
| --- | --- | --- |
| [List User Properties](actions/list-user-properties.md) | read |  |

### User Segment

| Action | Operation | Description |
| --- | --- | --- |
| [List User Segments](actions/list-user-segments.md) | read |  |

### Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate API Key](actions/validate-api-key.md) | read |  |

### Web Activity Link

| Action | Operation | Description |
| --- | --- | --- |
| [Link Web Activity to User](actions/link-web-activity-to-user.md) | create |  |

