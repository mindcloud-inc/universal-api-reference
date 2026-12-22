# <img src="https://images.mindcloud.co/apps/icons/zoho-desk-1024x1024_1775226880891.png" alt="Zoho Desk logo" width="28" height="28"> Zoho Desk: Universal API

Manage Zoho Desk tickets, contacts, accounts, departments, organization metadata, and webhooks from MindCloud.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoDesk/latest
- **Category:** Support / Ticketing
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/desk/
- **Vendor API docs:** https://desk.zoho.com/DeskAPIDocument

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create |  |
| [Get Account](actions/get-account.md) | read |  |
| [List Accounts](actions/list-accounts.md) | read |  |
| [Search Accounts](actions/search-accounts.md) | read |  |
| [Update Account](actions/update-account.md) | update |  |

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [List Channels](actions/list-channels.md) | read | Retrieve currently installed channels including `System`, `Channel Integration` and `Instant Messaging` channels. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket Comment](actions/create-ticket-comment.md) | create |  |
| [List Ticket Comments](actions/list-ticket-comments.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Search Contacts](actions/search-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Fields In Module](actions/list-organization-fields-in-module.md) | read |  |

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Department](actions/get-department.md) | read |  |
| [List Departments](actions/list-departments.md) | read |  |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [List Layouts](actions/list-layouts.md) | read | Retrieve a list of all the layouts configured for a module. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read |  |

### Threads

| Action | Operation | Description |
| --- | --- | --- |
| [List Threads](actions/list-threads.md) | read |  |

### Ticket Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Associate Tag](actions/associate-tag.md) | create | This API adds a single tag or multiple tags to a ticket. |
| [Dissociate Tag](actions/dissociate-tag.md) | create | This API removes a single tag or multiple tags from a ticket. |
| [List Tags on a Ticket](actions/list-tags-on-a-ticket.md) | read | This API lists tags associated with a ticket. |
| [Search Tags](actions/search-tags.md) | read | This API searches for tags added in your help desk portal |
| [List Ticket Tags](actions/search-tags-copy.md) | read | This API searches for tags added in your help desk portal |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket](actions/create-ticket.md) | create |  |
| [Get Ticket](actions/get-ticket.md) | read |  |
| [List Tickets](actions/list-tickets.md) | read | List Tickets with optional filters |
| [Move Ticket](actions/move-ticket.md) | update |  |
| [Search Tickets](actions/search-tickets.md) | read |  |
| [Update Ticket](actions/update-ticket.md) | update |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read | Retrieve the configuration details and permissions defined for the profile of the currently logged in user. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read |  |

