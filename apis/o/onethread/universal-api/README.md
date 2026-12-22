# <img src="https://images.mindcloud.co/apps/icons/images-21_1776200222450.png" alt="Onethread logo" width="28" height="28"> Onethread: Universal API

Project management and collaboration wrapper for Onethread.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/onethread/latest
- **Category:** Productivity / Project Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.onethread.app/
- **Vendor API docs:** https://docs.onethreadapp.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Meta Data](actions/get-user-meta-data.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onethread/actions/get-user-meta-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Timeline](actions/get-account-timeline.md) | read |  |
| [Get Company Activity Log](actions/get-company-activity-log.md) | read |  |
| [Get Company Tracking](actions/get-company-tracking.md) | read |  |
| [Get Track](actions/get-track.md) | create |  |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [List Comments](actions/list-comments.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Profile](actions/get-company-profile.md) | read |  |
| [Get Company Role](actions/get-company-role.md) | read |  |
| [Search Companies](actions/search-companies.md) | read |  |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [List Room Chats](actions/list-room-chats.md) | read |  |
| [List Rooms](actions/list-rooms.md) | read |  |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Suggest Labels](actions/suggest-labels.md) | read |  |
| [Suggest Labels By Company](actions/suggest-labels-by-company.md) | read |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | create |  |
| [List Unread Messages](actions/list-unread-messages.md) | read |  |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notifications](actions/get-notifications.md) | read |  |
| [Mark Notifications Seen](actions/mark-notifications-seen.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project List Overview](actions/get-project-list-overview.md) | read |  |
| [Get Project Overview](actions/get-project-overview.md) | read |  |
| [Get Project Tracking](actions/get-project-tracking.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Show Project Files](actions/show-project-files.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subtask Tracking](actions/get-subtask-tracking.md) | read |  |
| [Get Task Tracking](actions/get-task-tracking.md) | read |  |
| [List Project Tasks](actions/list-project-tasks.md) | read |  |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Associate Members](actions/list-associate-members.md) | read |  |
| [List Team Members](actions/list-team-members.md) | read |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Meta Data](actions/get-user-meta-data.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |
| [Get Account Skill Area](actions/get-account-skill-area.md) | read |  |
| [Get Auth Token (Email and Password)](actions/get-auth-token-email-and-password.md) | create |  |

