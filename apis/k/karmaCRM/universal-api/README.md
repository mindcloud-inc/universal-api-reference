# <img src="https://images.mindcloud.co/apps/icons/karma-crm_1774544249656.png" alt="Karma CRM logo" width="28" height="28"> Karma CRM: Universal API

Manage customers, tasks, and sales workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/karmaCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.karmacrm.com/
- **Vendor API docs:** https://docs.karmacrm.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Social Account Types](actions/list-social-account-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/karmaCRM/actions/list-social-account-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create | Creates a new activity in Karma CRM. |
| [Delete Activity](actions/delete-activity.md) | delete | Deletes an existing activity from Karma CRM. |
| [Get Activity](actions/get-activity.md) | read | Retrieves a specific activity from Karma CRM. |
| [List Activities](actions/list-activities.md) | read | Retrieves a list of activities from Karma CRM. |
| [List Related Activities](actions/list-related-activities.md) | read | Retrieves activities related to a contact in Karma CRM. |
| [Update Activity](actions/update-activity.md) | update | Updates an existing activity in Karma CRM. |

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Attachment](actions/create-attachment.md) | create | Creates an attachment in Karma CRM. |

### Authorization

| Action | Operation | Description |
| --- | --- | --- |
| [List Authorizations](actions/list-authorizations.md) | read | Retrieves integration authorizations from Karma CRM. |

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar](actions/create-calendar.md) | create | Creates a new calendar in Karma CRM. |
| [List Calendars](actions/list-calendars.md) | read | Retrieves a list of calendars from Karma CRM. |
| [Update Calendar](actions/update-calendar.md) | update | Updates an existing calendar in Karma CRM. |

### Campaign Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Campaign](actions/apply-campaign.md) | create | Applies a campaign to a record in Karma CRM. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Karma CRM. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from Karma CRM. |
| [Get Company](actions/get-company.md) | read | Retrieves a specific company from Karma CRM. |
| [List Companies](actions/list-companies.md) | read | Retrieves a list of companies from Karma CRM. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Karma CRM. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Karma CRM. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Karma CRM. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a specific contact from Karma CRM. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from Karma CRM. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Karma CRM. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in Karma CRM. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes an existing deal from Karma CRM. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a specific deal from Karma CRM. |
| [List Deals](actions/list-deals.md) | read | Retrieves a list of deals from Karma CRM. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in Karma CRM. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Email Draft](actions/delete-email-draft.md) | delete | Deletes an email draft from Karma CRM. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Notes](actions/list-notes.md) | read | Retrieves note histories from Karma CRM. |

### Social Account Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Social Account Types](actions/list-social-account-types.md) | read | Retrieves social account types from Karma CRM. |

