# <img src="https://images.mindcloud.co/apps/icons/zendesk_1772651870185.png" alt="Zendesk logo" width="28" height="28"> Zendesk: Universal API

Manage tickets, answer customers, build help centers, and track service.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zendesk/latest
- **Category:** Support / Ticketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zendesk.com
- **Vendor API docs:** https://developer.zendesk.com/api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zendesk/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Auditlog

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Audits](actions/list-ticket-audits.md) | read | Retrieves audits for a Zendesk ticket. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Forms](actions/list-ticket-forms.md) | read | Retrieves a list of Zendesk ticket forms. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Zendesk. |
| [List Groups](actions/list-groups.md) | read | Retrieves a list of groups from Zendesk. |

### Groupmembership

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group Membership](actions/create-group-membership.md) | create | Creates a new group membership in Zendesk. |
| [List Group Memberships](actions/list-group-memberships.md) | read | Retrieves a list of group memberships from Zendesk. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create | Creates a new organization in Zendesk. |
| [Delete Organization](actions/delete-organization.md) | delete | Deletes an existing organization from Zendesk. |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Zendesk. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves a list of organizations from Zendesk. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in Zendesk. |

### Organizationmembership

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization Membership](actions/create-organization-membership.md) | create | Creates a new organization membership in Zendesk. |
| [List Organization Memberships](actions/list-organization-memberships.md) | read | Retrieves a list of organization memberships from Zendesk. |

### Searchresult

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read | Finds records in Zendesk by search query. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create | Creates a new ticket in Zendesk. |
| [Delete Ticket](actions/delete-ticket.md) | delete | Deletes an existing ticket from Zendesk. |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves a ticket from Zendesk. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves a list of tickets from Zendesk. |
| [Update Ticket](actions/update-ticket.md) | update | Updates an existing ticket in Zendesk. |

### Ticketcomment

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Comments](actions/list-ticket-comments.md) | read | Retrieves comments for a Zendesk ticket. |

### Ticketfield

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Fields](actions/list-ticket-fields.md) | read | Retrieves a list of Zendesk ticket fields. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Zendesk. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Zendesk. |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Zendesk. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Zendesk. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from Zendesk. |
| [Search Users](actions/search-users.md) | read | Finds users in Zendesk by search query. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Zendesk. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [List Views](actions/list-views.md) | read | Retrieves a list of views from Zendesk. |

### Viewexecution

| Action | Operation | Description |
| --- | --- | --- |
| [Execute View](actions/execute-view.md) | read | Retrieves results for a Zendesk view. |

