# <img src="https://images.mindcloud.co/apps/icons/favicon-app-crmincloud-it-48x48_1777381308427.png" alt="CRM in Cloud logo" width="28" height="28"> CRM in Cloud: Universal API

CRM in Cloud is TeamSystem's CRM platform for managing companies, contacts, leads, opportunities, activities, quotes, orders, and related sales workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cRMInCloud/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.teamsystem.com/store/crm-in-cloud/
- **Vendor API docs:** https://app.crmincloud.it/api/v1/Docs/Home

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Count activities](actions/count-activities.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cRMInCloud/actions/count-activities/run" \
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
| [Search activities](actions/search-activities.md) | read | Finds activities in CRM in Cloud. |

### Activity Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count activities](actions/count-activities.md) | read | Retrieves the number of activities in CRM in Cloud. |

### Activity Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get new activity instance](actions/get-new-activity-instance.md) | read | Retrieves a new activity template from CRM in Cloud. |

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Search appointments](actions/search-appointments.md) | read | Finds appointments in CRM in Cloud. |

### Appointment Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count appointments](actions/count-appointments.md) | read | Retrieves the number of appointments in CRM in Cloud. |

### Appointment Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get new appointment instance](actions/get-new-appointment-instance.md) | read | Retrieves a new appointment template from CRM in Cloud. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Search companies](actions/search-companies.md) | read | Finds companies in CRM in Cloud. |

### Company Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count companies](actions/count-companies.md) | read | Retrieves the number of companies in CRM in Cloud. |

### Company Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get new company instance](actions/get-new-company-instance.md) | read | Retrieves a new company template from CRM in Cloud. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Search contacts](actions/search-contacts.md) | read | Finds contacts in CRM in Cloud. |

### Contact Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count contacts](actions/count-contacts.md) | read | Retrieves the number of contacts in CRM in Cloud. |

### Contact Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get new contact instance](actions/get-new-contact-instance.md) | read | Retrieves a new contact template from CRM in Cloud. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Search leads](actions/search-leads.md) | read | Finds leads in CRM in Cloud. |

### Lead Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count leads](actions/count-leads.md) | read | Retrieves the number of leads in CRM in Cloud. |

### Lead Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get new lead instance](actions/get-new-lead-instance.md) | read | Retrieves a new lead template from CRM in Cloud. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Search lists](actions/search-lists.md) | read | Finds lists in CRM in Cloud. |

### List Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count lists](actions/count-lists.md) | read | Retrieves the number of lists in CRM in Cloud. |

### List Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get new list instance](actions/get-new-list-instance.md) | read | Retrieves a new list template from CRM in Cloud. |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [Search opportunities](actions/search-opportunities.md) | read | Finds opportunities in CRM in Cloud. |

### Opportunity Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count opportunities](actions/count-opportunities.md) | read | Retrieves the number of opportunities in CRM in Cloud. |

### Opportunity Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get new opportunity instance](actions/get-new-opportunity-instance.md) | read | Retrieves a new opportunity template from CRM in Cloud. |

### Storage Item

| Action | Operation | Description |
| --- | --- | --- |
| [Search storage items](actions/search-storage-items.md) | read | Finds storage items in CRM in Cloud. |

### Storage Item Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count storage items](actions/count-storage-items.md) | read | Retrieves the number of storage items in CRM in Cloud. |

### Storage Item Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get new storage item instance](actions/get-new-storage-item-instance.md) | read | Retrieves a new storage item template from CRM in Cloud. |

