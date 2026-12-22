# <img src="https://images.mindcloud.co/apps/icons/zoho-crm_1782741849165.png" alt="Zoho CRM logo" width="28" height="28"> Zoho CRM: Universal API

Manage leads, contacts, deals, and sales activities

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 49
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/crm/
- **Vendor API docs:** https://www.zoho.com/crm/developer/docs/api/v8/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organization Details](actions/get-organization-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/get-organization-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (49)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new account in Zoho CRM. |
| [Search Accounts](actions/search-accounts.md) | read | Finds account records in Zoho CRM by search criteria. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in Zoho CRM. |
| [Upsert Account](actions/upsert-account.md) | create | Finds an account in Zoho CRM, or creates one if needed. |

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Accounts](actions/create-accounts-batch.md) | create |  |
| [Update Accounts](actions/update-accounts-batch.md) | update |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account record from Zoho CRM. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves account records from Zoho CRM. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Zoho CRM. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact record from Zoho CRM. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contact records from Zoho CRM. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contact records in Zoho CRM by search criteria. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Zoho CRM. |
| [Upsert Contact](actions/upsert-contact.md) | create | Finds a contact in Zoho CRM, or creates one if needed. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contacts](actions/create-contacts-batch.md) | create |  |
| [Update Contacts](actions/update-contacts-batch.md) | update |  |

### Coql Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Records through COQL Query](actions/get-records-through-coql-query.md) | read | Retrieves records from Zoho CRM using a COQL query. |

### Custom Object

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Objects](actions/list-custom-objects.md) | read |  |

### Custom Object Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Object Record](actions/create-custom-object-record.md) | create |  |
| [Get Custom Object Record](actions/get-custom-object-record.md) | read |  |
| [Update Custom Object Record](actions/update-custom-object-record.md) | update |  |
| [Upsert Custom Object Record](actions/upsert-custom-object-record.md) | create |  |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in Zoho CRM. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a deal record from Zoho CRM. |
| [List Deals](actions/list-deals.md) | read | Retrieves deal records from Zoho CRM. |
| [Search Deals](actions/search-deals.md) | read | Finds deal records in Zoho CRM by search criteria. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in Zoho CRM. |
| [Upsert Deal](actions/upsert-deal.md) | create | Finds a deal in Zoho CRM, or creates one if needed. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Opportunity Group](actions/get-opportunity-group.md) | read | Retrieves an Opportunity Group from Zoho CRM. |

### Field Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fields Metadata](actions/get-fields-metadata.md) | read | Retrieves field metadata for a Zoho CRM module. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Lead](actions/convert-lead.md) | update | Converts a lead into CRM records in Zoho CRM. |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in Zoho CRM. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead record from Zoho CRM. |
| [List Leads](actions/list-leads.md) | read | Retrieves lead records from Zoho CRM. |
| [Search Leads](actions/search-leads.md) | read | Finds lead records in Zoho CRM by search criteria. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in Zoho CRM. |
| [Upsert Lead](actions/upsert-lead.md) | create | Finds a lead in Zoho CRM, or creates one if needed. |

### Module

| Action | Operation | Description |
| --- | --- | --- |
| [Get Modules](actions/get-modules.md) | read | Retrieves available modules from Zoho CRM. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note for Record](actions/create-note-for-record.md) | create | Creates a new note for a Zoho CRM record. |
| [Get Notes for Record](actions/get-notes-for-record.md) | read | Retrieves notes for a Zoho CRM record. |
| [Update Note](actions/update-note.md) | update | Updates an existing note in Zoho CRM. |

### Opportunity Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity Group](actions/create-opportunity-group.md) | create | Creates a new Opportunity Group in Zoho CRM. |
| [Search Opportunity Groups](actions/search-opportunity-groups.md) | read | Finds Opportunity Groups in Zoho CRM by search criteria. |
| [Update Opportunity Group](actions/update-opportunity-group.md) | update |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Details](actions/get-organization-details.md) | read | Retrieves organization details from Zoho CRM. |

### Registration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Registrations](actions/create-registrations-batch.md) | create |  |
| [Update Registrations](actions/update-registrations-batch.md) | update |  |

### Related Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Related Records](actions/get-related-records.md) | read | Retrieves related records for a Zoho CRM record. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Users](actions/get-users.md) | read | Retrieves user records from Zoho CRM. |

