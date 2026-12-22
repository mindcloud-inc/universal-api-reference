# <img src="https://images.mindcloud.co/apps/icons/salesmate_1773694413157.png" alt="Salesmate logo" width="28" height="28"> Salesmate: Universal API

Manage contacts, companies, deals, activities, and notes in Salesmate

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/salesmate/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.salesmate.io
- **Vendor API docs:** https://apidocs.salesmate.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Active Users](actions/get-active-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesmate/actions/get-active-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Add Activity](actions/add-activity.md) | create |  |
| [Delete Activity](actions/delete-activity.md) | delete |  |
| [Get Activity](actions/get-activity.md) | read |  |
| [Search Activities](actions/search-activities.md) | read |  |
| [Update Activity](actions/update-activity.md) | update |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Add Company](actions/add-company.md) | create |  |
| [Delete Company](actions/delete-company.md) | delete |  |
| [Get Company](actions/get-company.md) | read |  |
| [Search Companies](actions/search-companies.md) | read |  |
| [Update Company](actions/update-company.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact](actions/add-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [Search Contacts](actions/search-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Add Deal](actions/add-deal.md) | create |  |
| [Delete Deal](actions/delete-deal.md) | delete |  |
| [Get Deal](actions/get-deal.md) | read |  |
| [Search Deals](actions/search-deals.md) | read |  |
| [Update Deal](actions/update-deal.md) | update |  |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Add Company Note](actions/add-company-note.md) | create |  |
| [Add Contact Note](actions/add-contact-note.md) | create |  |
| [Add Deal Note](actions/add-deal-note.md) | create |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active Users](actions/get-active-users.md) | read |  |

