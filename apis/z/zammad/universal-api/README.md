# <img src="https://images.mindcloud.co/apps/icons/zammad_1776096891972.png" alt="Zammad logo" width="28" height="28"> Zammad: Universal API

Manage support tickets, users, and helpdesk workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zammad/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://zammad.com
- **Vendor API docs:** https://docs.zammad.org/en/latest/api/intro.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zammad/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (27)

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Zammad. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Zammad. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Zammad. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Zammad. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Zammad. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create | Creates a new organization in Zammad. |
| [Delete Organization](actions/delete-organization.md) | delete | Deletes an existing organization from Zammad. |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Zammad. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Zammad. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in Zammad. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role](actions/create-role.md) | create | Creates a new role in Zammad. |
| [Get Role](actions/get-role.md) | read | Retrieves a role from Zammad. |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from Zammad. |
| [Update Role](actions/update-role.md) | update | Updates an existing role in Zammad. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Tags](actions/list-ticket-tags.md) | read | Retrieves ticket tags from Zammad. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Ticket](actions/delete-ticket.md) | delete | Deletes an existing ticket from Zammad. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves tickets from Zammad. |
| [Search Tickets](actions/search-tickets.md) | read | Finds tickets in Zammad by search query. |

### Ticket Priority

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket Priority](actions/get-ticket-priority.md) | read | Retrieves a ticket priority from Zammad. |
| [List Ticket Priorities](actions/list-ticket-priorities.md) | read | Retrieves ticket priorities from Zammad. |

### Ticket State

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket State](actions/get-ticket-state.md) | read | Retrieves a ticket state from Zammad. |
| [List Ticket States](actions/list-ticket-states.md) | read | Retrieves ticket states from Zammad. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Zammad. |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Zammad. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Zammad. |
| [List Users](actions/list-users.md) | read | Retrieves users from Zammad. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Zammad. |

