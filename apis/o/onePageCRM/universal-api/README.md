# <img src="https://images.mindcloud.co/apps/icons/one-page-crm_1773153685406.png" alt="OnePageCRM logo" width="28" height="28"> OnePageCRM: Universal API

Track leads, manage contacts, and follow up on sales

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/onePageCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.onepagecrm.com/
- **Vendor API docs:** https://developer.onepagecrm.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onePageCRM/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Action

| Action | Operation | Description |
| --- | --- | --- |
| [Create Action](actions/create-action.md) | create | Creates a new action in OnePageCRM. |
| [Get Action](actions/get-action.md) | read | Retrieves an action from OnePageCRM. |
| [List Actions](actions/list-actions.md) | read | Retrieves actions from OnePageCRM. |
| [Mark Action as Done](actions/mark-action-as-done.md) | update | Marks an action as done in OnePageCRM. |
| [Update Action](actions/update-action.md) | update | Updates an existing action in OnePageCRM. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves a company from OnePageCRM. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from OnePageCRM. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in OnePageCRM. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Change Contact Owner](actions/change-contact-owner.md) | update | Changes a contact's owner in OnePageCRM. |
| [Change Contact Status](actions/change-contact-status.md) | update | Changes a contact's status in OnePageCRM. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in OnePageCRM. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from OnePageCRM. |
| [List Action Stream Contacts](actions/list-action-stream-contacts.md) | read | Retrieves contacts from OnePageCRM prioritized by next action. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from OnePageCRM. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in OnePageCRM. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in OnePageCRM. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a deal from OnePageCRM. |
| [List Deals](actions/list-deals.md) | read | Retrieves deals from OnePageCRM. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in OnePageCRM. |

### Lead Source

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Sources](actions/list-lead-sources.md) | read | Retrieves lead sources from OnePageCRM. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note in OnePageCRM. |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from OnePageCRM. |

### Pipeline

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from OnePageCRM. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Statuses](actions/list-statuses.md) | read | Retrieves statuses from OnePageCRM. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from OnePageCRM. |

