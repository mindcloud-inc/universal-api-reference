# <img src="https://images.mindcloud.co/apps/icons/moco_1773261432020.png" alt="Moco logo" width="28" height="28"> Moco: Universal API

Track project time, manage invoices, and view team workloads in MOCO

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/moco/latest
- **Category:** Productivity / Project Management
- **Actions:** 48
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mocoapp.com/
- **Vendor API docs:** https://everii-group.github.io/mocoapp-api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Profile](actions/get-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moco/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (48)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create |  |
| [Update Activity](actions/update-activity.md) | update |  |

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity](actions/get-activity.md) | read |  |
| [List Activities](actions/list-activities.md) | read |  |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Comment](actions/get-comment.md) | read |  |
| [List Comments](actions/list-comments.md) | read |  |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create |  |
| [Update Comment](actions/update-comment.md) | update |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create |  |
| [Update Company](actions/update-company.md) | update |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deal](actions/get-deal.md) | read |  |
| [List Deals](actions/list-deals.md) | read |  |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create |  |
| [Update Deal](actions/update-deal.md) | update |  |

### Expenses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase](actions/create-purchase.md) | create |  |
| [Update Purchase](actions/update-purchase.md) | update |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [Update Invoice Status](actions/update-invoice-status.md) | update |  |

### Offer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Offer](actions/get-offer.md) | read |  |
| [List Offers](actions/list-offers.md) | read |  |

### Offers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Offer](actions/create-offer.md) | create |  |
| [Update Offer Status](actions/update-offer-status.md) | update |  |

### Planning Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Planning Entries](actions/list-planning-entries.md) | read |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read |  |
| [List Assigned Projects](actions/list-assigned-projects.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Update Project](actions/update-project.md) | update |  |

### Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase](actions/get-purchase.md) | read |  |
| [List Purchases](actions/list-purchases.md) | read |  |

### Resource Allocations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Planning Entry](actions/create-planning-entry.md) | create |  |
| [Update Planning Entry](actions/update-planning-entry.md) | update |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Schedules](actions/list-schedules.md) | read |  |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schedule](actions/create-schedule.md) | create |  |
| [Update Schedule](actions/update-schedule.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [Update User](actions/update-user.md) | update |  |

