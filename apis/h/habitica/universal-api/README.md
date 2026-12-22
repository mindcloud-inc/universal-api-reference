# <img src="https://images.mindcloud.co/apps/icons/habitica_1775489466258.png" alt="Habitica logo" width="28" height="28"> Habitica: Universal API

Habitica API integration for tasks, tags, user profile, and related productivity workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/habitica/latest
- **Category:** Productivity / Project Management
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://habitica.com
- **Vendor API docs:** https://habitica.com/apidoc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/habitica/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Read Notifications](actions/read-notifications.md) | update | Marks notifications as read in Habitica. |

### Checklist Item

| Action | Operation | Description |
| --- | --- | --- |
| [Add Checklist Item](actions/add-checklist-item.md) | create | Adds a checklist item to a Habitica task. |
| [Remove Checklist Item](actions/remove-checklist-item.md) | delete | Deletes a checklist item from Habitica. |
| [Score Checklist Item](actions/score-checklist-item.md) | update | Scores a checklist item in Habitica. |
| [Update Checklist Item](actions/update-checklist-item.md) | update | Updates a checklist item in Habitica. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Inbox Messages](actions/list-inbox-messages.md) | read | Retrieves inbox messages from Habitica. |
| [Send Private Message](actions/send-private-message.md) | create | Sends a private message to a Habitica member. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory Buy List](actions/get-inventory-buy-list.md) | read | Retrieves items available for purchase in Habitica. |
| [List In-App Rewards](actions/list-in-app-rewards.md) | read | Retrieves in-app rewards from Habitica. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Status](actions/get-status.md) | read | Retrieves Habitica API status information. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Habitica. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Habitica. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from Habitica. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Habitica. |
| [Reorder Tags](actions/reorder-tags.md) | update | Reorders tags in Habitica. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Habitica. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tag To Task](actions/add-tag-to-task.md) | update | Adds a tag to a Habitica task. |
| [Create Task](actions/create-task.md) | create | Creates a new task in Habitica. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Habitica. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Habitica. |
| [List User Tasks](actions/list-user-tasks.md) | read | Retrieves the current user's tasks from Habitica. |
| [Remove Tag From Task](actions/remove-tag-from-task.md) | update | Removes a tag from a Habitica task. |
| [Score Task](actions/score-task.md) | update | Scores a task in Habitica. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Habitica. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves the current user from Habitica. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Anonymized User Data](actions/get-anonymized-user-data.md) | read | Retrieves anonymized user data from Habitica. |
| [Get Member](actions/get-member.md) | read | Retrieves a member from Habitica. |
| [Get Member Achievements](actions/get-member-achievements.md) | read | Retrieves a member's achievements from Habitica. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Habitica. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Habitica. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Habitica. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Habitica. |

