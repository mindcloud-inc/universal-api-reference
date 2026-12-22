# <img src="https://images.mindcloud.co/apps/icons/support-bee_1774383129121.png" alt="SupportBee logo" width="28" height="28"> SupportBee: Universal API

SupportBee is a customer support help desk and shared inbox platform for managing tickets, replies, comments, teams, labels, and inbox workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/supportBee/latest
- **Category:** Support / Ticketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://supportbee.com
- **Vendor API docs:** https://supportbee.com/docs/api/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tickets](actions/list-tickets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supportBee/actions/list-tickets/run" \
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

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a comment on a SupportBee ticket. |
| [List Ticket Comments](actions/list-ticket-comments.md) | read | Retrieves comments for a SupportBee ticket. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [List Labels](actions/list-labels.md) | read | Retrieves labels from SupportBee. |

### Reply

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reply](actions/create-reply.md) | create | Creates a reply on a SupportBee ticket. |
| [List Ticket Replies](actions/list-ticket-replies.md) | read | Retrieves replies for a SupportBee ticket. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from SupportBee. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Add Label to Ticket](actions/add-label-to-ticket.md) | update | Adds a label to a SupportBee ticket. |
| [Archive Ticket](actions/archive-ticket.md) | update | Archives a ticket in SupportBee. |
| [Assign Ticket to Team](actions/assign-ticket-to-team.md) | update | Assigns a SupportBee ticket to a team. |
| [Assign Ticket to User](actions/assign-ticket-to-user.md) | update | Assigns a SupportBee ticket to a user. |
| [Create Ticket](actions/create-ticket.md) | create | Creates a new ticket in SupportBee. |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves a ticket from SupportBee. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves tickets from SupportBee. |
| [Mark Ticket Answered](actions/mark-ticket-answered.md) | update | Marks a SupportBee ticket as answered. |
| [Mark Ticket as Spam](actions/mark-ticket-as-spam.md) | update | Marks a SupportBee ticket as spam. |
| [Mark Ticket Unanswered](actions/mark-ticket-unanswered.md) | update | Marks a SupportBee ticket as unanswered. |
| [Restore Ticket](actions/restore-ticket.md) | update | Restores a trashed SupportBee ticket. |
| [Search Tickets](actions/search-tickets.md) | read | Finds tickets in SupportBee by search query. |
| [Trash Ticket](actions/trash-ticket.md) | update | Moves a SupportBee ticket to trash. |
| [Unarchive Ticket](actions/unarchive-ticket.md) | update | Unarchives a ticket in SupportBee. |
| [Unassign Ticket from Team](actions/unassign-ticket-from-team.md) | update | Unassigns a SupportBee ticket from its team. |
| [Unassign Ticket from User](actions/unassign-ticket-from-user.md) | update | Unassigns a SupportBee ticket from its user. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user or customer group from SupportBee. |
| [List Users](actions/list-users.md) | read | Retrieves users and customer groups from SupportBee. |

