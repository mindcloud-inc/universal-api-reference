# <img src="https://images.mindcloud.co/apps/icons/connect-256_1775166604882.png" alt="Zoho Connect logo" width="28" height="28"> Zoho Connect: Universal API

Zoho Connect is Zoho's workplace social network and collaboration platform for networks, groups, feeds, tasks, events, and people discovery.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoConnect/latest
- **Category:** Communication / Team Messaging
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/connect/
- **Vendor API docs:** https://www.zoho.com/connect/api/intro.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get All Networks](actions/get-all-networks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-all-networks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [Add Member to a Board](actions/add-member-to-a-board.md) | create | Adds members to a board in Zoho Connect. |
| [Create Board](actions/create-board.md) | create | Creates a new board in Zoho Connect. |
| [Get Board Sections](actions/get-board-sections.md) | read | Retrieves board sections from Zoho Connect. |
| [Get My Boards](actions/get-my-boards.md) | read | Retrieves your boards from Zoho Connect. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment](actions/add-comment.md) | create | Creates a new comment in Zoho Connect. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Add Event Invitees](actions/add-event-invitees.md) | create | Adds invitees to an event in Zoho Connect. |
| [Add Event Reminder](actions/add-event-reminder.md) | create | Adds a reminder to an event in Zoho Connect. |
| [Create Event](actions/create-event.md) | create | Creates a new event in Zoho Connect. |
| [Remove Event Reminder](actions/remove-event-reminder.md) | delete | Removes a reminder from a Zoho Connect event. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in Zoho Connect. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add User to a Group](actions/add-user-to-a-group.md) | create | Adds users to a group in Zoho Connect. |
| [Create Group](actions/create-group.md) | create | Creates a new group in Zoho Connect. |
| [Get All Groups](actions/get-all-groups.md) | read | Retrieves all groups from Zoho Connect. |
| [Get User Groups](actions/get-user-groups.md) | read | Retrieves a user's groups from Zoho Connect. |
| [Leave Group](actions/leave-group.md) | delete | Leaves a group in Zoho Connect. |

### Network Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Network Members](actions/get-all-network-members.md) | read | Retrieves all network members from Zoho Connect. |

### Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Feeds & Group Feeds](actions/get-my-feeds-group-feeds.md) | read | Retrieves your feeds and group feeds from Zoho Connect. |
| [Get Single Feed](actions/get-single-feed.md) | read | Retrieves a single feed from Zoho Connect. |
| [Get User Feed](actions/get-user-feed.md) | read | Retrieves a user's feed from Zoho Connect. |
| [Start a Feed](actions/start-a-feed.md) | create | Creates a new feed in Zoho Connect. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Task](actions/complete-task.md) | update | Completes a task in Zoho Connect. |
| [Create Task](actions/create-task.md) | create | Creates a new task in Zoho Connect. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Zoho Connect. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Networks](actions/get-all-networks.md) | read | Retrieves all networks from Zoho Connect. |

