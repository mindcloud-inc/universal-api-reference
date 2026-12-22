# <img src="https://images.mindcloud.co/apps/icons/unnamed_1775056574544.png" alt="Jooto logo" width="28" height="28"> Jooto: Universal API

Jooto is a project and task management platform for boards, tasks, checklists, comments, notifications, and organization data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jooto/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.jooto.com/
- **Vendor API docs:** https://www.jooto.com/api/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jooto/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Board Activities](actions/list-board-activities.md) | read | Retrieves activity history from a specific Jooto board. |
| [List Public Board Activities](actions/list-public-board-activities.md) | read | Retrieves activity history from a public Jooto board. |
| [List Task Activities](actions/list-task-activities.md) | read | Retrieves activity logs for a specific task in Jooto. |

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Board Attachments](actions/list-public-board-attachments.md) | read | Retrieves attachments from a public Jooto project board. |

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [Get Board](actions/get-board.md) | read | Retrieves details for a specific Jooto project board. |
| [Get Public Board](actions/get-public-board.md) | read | Retrieves details for a public Jooto project board. |
| [List Boards](actions/list-boards.md) | read | Retrieves a list of project boards from Jooto. |
| [List Favorite Boards](actions/list-favorite-boards.md) | read | Retrieves favorite project boards from Jooto. |
| [List Public Boards](actions/list-public-boards.md) | read | Retrieves public project boards from Jooto. |
| [List Public Favorite Boards](actions/list-public-favorite-boards.md) | read | Retrieves favorite boards from Jooto's public API. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read |  |
| [List Categories](actions/list-categories.md) | read |  |

### Checklist

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Task Checklists](actions/list-public-task-checklists.md) | read | Retrieves checklists for a public task in Jooto. |
| [List Task Checklists](actions/list-task-checklists.md) | read | Retrieves checklists for a specific task in Jooto. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Task Comments](actions/list-public-task-comments.md) | read | Retrieves comments for a public task in Jooto. |
| [List Task Comments](actions/list-task-comments.md) | read | Retrieves comments for a specific task in Jooto. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [List Board Lists](actions/list-board-lists.md) | read | Retrieves lists from a specific Jooto project board. |
| [List Public Board Lists](actions/list-public-board-lists.md) | read | Retrieves lists from a public Jooto project board. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rate Limit](actions/get-rate-limit.md) | read | Retrieves current API rate limit details from Jooto. |
| [Get Unread Notification Count](actions/get-unread-notification-count.md) | read |  |
| [Get Unread System Notification Count](actions/get-unread-system-notification-count.md) | read |  |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification](actions/get-notification.md) | read |  |
| [List Notification Types](actions/list-notification-types.md) | read |  |
| [List Notifications](actions/list-notifications.md) | read | Retrieves a list of notifications from Jooto. |
| [List Public Notifications](actions/list-public-notifications.md) | read | Retrieves a list of public notifications from Jooto. |
| [List System Notifications](actions/list-system-notifications.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read |  |

### Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification Settings](actions/get-notification-settings.md) | read |  |
| [Get Public Board Notification Config](actions/get-public-board-notification-config.md) | read | Retrieves notification settings for a public Jooto board. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Get Public User Role](actions/get-public-user-role.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task](actions/get-task.md) | read |  |
| [List My Tasks](actions/list-my-tasks.md) | read |  |
| [List Public Board Tasks](actions/list-public-board-tasks.md) | read | Retrieves tasks from a public Jooto project board. |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Search Public Board](actions/search-public-board.md) | read | Finds tasks within a public Jooto project board. |
| [Search Tasks](actions/search-tasks.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Public User](actions/get-public-user.md) | read | Retrieves details for a public Jooto user. |
| [List Public Board Users](actions/list-public-board-users.md) | read | Retrieves users from a public Jooto project board. |
| [List Public Users](actions/list-public-users.md) | read | Retrieves a list of public users from Jooto. |

