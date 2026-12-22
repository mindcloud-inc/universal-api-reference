# <img src="https://images.mindcloud.co/apps/icons/salespanel_1774900242261.png" alt="Salespanel logo" width="28" height="28"> Salespanel: Universal API

Track leads, visitors, companies, and activities in Salespanel

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/salespanel/latest
- **Category:** Marketing
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://salespanel.io/
- **Vendor API docs:** https://salespanel.io/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salespanel/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (8)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Activities](actions/list-contact-activities.md) | read | Retrieves activities for a contact in Salespanel by ID or email. |
| [Log Custom Activity](actions/log-custom-activity.md) | create | Creates a custom activity in Salespanel for a visitor. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [List Visiting Companies](actions/list-visiting-companies.md) | read | Retrieves visiting companies from your Salespanel account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Identify Contact](actions/identify-contact.md) | update | Identifies a contact in Salespanel by associating an email. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your Salespanel account. |
| [Retrieve Contact](actions/retrieve-contact.md) | read | Retrieves a contact from your Salespanel account. |
| [Set Visitor Attributes](actions/set-visitor-attributes.md) | update | Updates custom visitor attributes in Salespanel. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from your Salespanel account. |

