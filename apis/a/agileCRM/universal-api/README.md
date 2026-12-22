# <img src="https://images.mindcloud.co/apps/icons/agile-crm_1771963638996.png" alt="Agile CRM logo" width="28" height="28"> Agile CRM: Universal API

Manage contacts, track deals, automate marketing, and support customers.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/agileCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.agilecrm.com
- **Vendor API docs:** https://github.com/agilecrm/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agileCRM/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (17)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Agile CRM. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from Agile CRM. |
| [List Companies](actions/list-companies.md) | read | Finds companies in Agile CRM by filters. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Agile CRM. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Agile CRM. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Agile CRM. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Agile CRM by ID. |
| [List Contacts](actions/list-contacts.md) | read | Finds contacts in Agile CRM by filters. |
| [Search Contacts and Companies](actions/search-contacts-and-companies.md) | read | Finds contacts and companies in Agile CRM. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Agile CRM. |
| [Update Contact Tags](actions/update-contact-tags.md) | update | Updates tags for a contact in Agile CRM. |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in Agile CRM. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes an existing deal from Agile CRM. |
| [List Deals](actions/list-deals.md) | read | Finds deals in Agile CRM by filters. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in Agile CRM. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note in Agile CRM. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Agile CRM. |

