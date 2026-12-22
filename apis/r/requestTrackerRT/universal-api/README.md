# <img src="https://images.mindcloud.co/apps/icons/request-tracker-rt_1774457764784.png" alt="Request Tracker (RT) logo" width="28" height="28"> Request Tracker (RT): Universal API

Request Tracker (RT) is Best Practical's ticketing and help desk platform for managing requests, queues, users, groups, and support workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/requestTrackerRT/latest
- **Category:** Support / Ticketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://requesttracker.com/
- **Vendor API docs:** https://docs.bestpractical.com/rt/6.0.2/RT/REST2.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Queues](actions/list-queues.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/requestTrackerRT/actions/list-queues/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket Attachments](actions/get-ticket-attachments.md) | read | Retrieves a ticket's attachments from Request Tracker. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Request Tracker. |
| [Get User Groups](actions/get-user-groups.md) | read | Retrieves a user's groups from Request Tracker. |
| [Search Groups](actions/search-groups.md) | read | Finds groups in Request Tracker. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Members](actions/get-group-members.md) | read | Retrieves a group's members from Request Tracker. |

### Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Queue](actions/create-queue.md) | create | Creates a new queue in Request Tracker. |
| [Get Queue](actions/get-queue.md) | read | Retrieves a queue from Request Tracker. |
| [List Queues](actions/list-queues.md) | read | Retrieves queues from Request Tracker. |
| [Search Queues](actions/search-queues.md) | read | Finds queues in Request Tracker. |
| [Update Queue](actions/update-queue.md) | update | Updates an existing queue in Request Tracker. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Comment on Ticket](actions/comment-on-ticket.md) | update | Adds a comment to a ticket in Request Tracker. |
| [Correspond on Ticket](actions/correspond-on-ticket.md) | update | Adds a reply to a ticket in Request Tracker. |
| [Create Ticket](actions/create-ticket.md) | create | Creates a new ticket in Request Tracker. |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves a ticket from Request Tracker. |
| [Search Tickets](actions/search-tickets.md) | read | Finds tickets in Request Tracker. |
| [Steal Ticket](actions/steal-ticket.md) | update | Reassigns a ticket to yourself in Request Tracker. |
| [Take Ticket](actions/take-ticket.md) | update | Assigns a ticket to yourself in Request Tracker. |
| [Untake Ticket](actions/untake-ticket.md) | update | Removes yourself from a ticket in Request Tracker. |
| [Update Ticket](actions/update-ticket.md) | update | Updates an existing ticket in Request Tracker. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket History](actions/get-ticket-history.md) | read | Retrieves a ticket's history from Request Tracker. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Request Tracker. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Request Tracker. |
| [Search Users](actions/search-users.md) | read | Finds users in Request Tracker. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Request Tracker. |

