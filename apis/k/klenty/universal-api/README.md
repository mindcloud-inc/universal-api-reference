# <img src="https://images.mindcloud.co/apps/icons/klenty_1774296439721.png" alt="Klenty logo" width="28" height="28"> Klenty: Universal API

Manage prospects, lists, cadences, and sales outreach

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/klenty/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.klenty.com
- **Vendor API docs:** https://support.klenty.com/en/collections/5599717-webhooks-apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/klenty/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Cadence

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Cadences](actions/list-company-cadences.md) | read | Retrieves company cadences from Klenty. |
| [List User Cadences](actions/list-user-cadences.md) | read | Retrieves user cadences from Klenty. |
| [Start Cadence](actions/start-cadence.md) | create | Starts a cadence in Klenty. |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Completion Details](actions/get-call-completion-details.md) | read | Retrieves call completion details from Klenty. |

### Email Engagement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Engagements](actions/get-email-engagements.md) | read | Retrieves email engagements from Klenty. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from Klenty. |

### Prospect

| Action | Operation | Description |
| --- | --- | --- |
| [Add Prospect Custom Field Value](actions/add-prospect-custom-field-value.md) | update | Adds a custom field value to a prospect in Klenty. |
| [Add Prospect To List](actions/add-prospect-to-list.md) | update | Adds a prospect to a list in Klenty. |
| [Add Tags To Prospect](actions/add-tags-to-prospect.md) | update | Adds tags to a prospect in Klenty. |
| [Bulk Create Prospects](actions/bulk-create-prospects.md) | create | Creates prospects in bulk in Klenty. |
| [Change Prospect To Do Not Contact](actions/change-prospect-to-do-not-contact.md) | update | Changes a prospect to do not contact in Klenty. |
| [Create Prospect](actions/create-prospect.md) | create | Creates a prospect in Klenty. |
| [Get Prospect By Email](actions/get-prospect-by-email.md) | read | Retrieves a prospect from Klenty by email. |
| [Get Prospect Status By Email](actions/get-prospect-status-by-email.md) | read | Retrieves prospect status from Klenty by email. |
| [Get Prospect Status By ID](actions/get-prospect-status-by-id.md) | read | Retrieves prospect status from Klenty by ID. |
| [Get Prospect With Custom Fields](actions/get-prospect-with-custom-fields.md) | read | Retrieves a prospect with custom fields from Klenty. |
| [List Prospects By Created Date](actions/list-prospects-by-created-date.md) | read | Retrieves prospects from Klenty by created date. |
| [List Prospects By Last Updated Date](actions/list-prospects-by-last-updated-date.md) | read | Retrieves prospects from Klenty by last updated date. |
| [List Prospects By List](actions/list-prospects-by-list.md) | read | Retrieves prospects from a Klenty list. |
| [Remove Tags From Prospect](actions/remove-tags-from-prospect.md) | update | Removes tags from a prospect in Klenty. |
| [Resume Cadence](actions/resume-cadence.md) | update | Resumes cadence for a prospect in Klenty. |
| [Revert Prospect From Do Not Contact](actions/revert-prospect-from-do-not-contact.md) | update | Reverts a prospect from do not contact in Klenty. |
| [Stop Cadence For Prospect](actions/stop-cadence-for-prospect.md) | update | Stops cadence for a prospect in Klenty. |
| [Stop Prospect Mails](actions/stop-prospect-mails.md) | update | Stops mails for a prospect in Klenty. |
| [Unsubscribe Prospect](actions/unsubscribe-prospect.md) | update | Unsubscribes a prospect in Klenty. |
| [Update Prospect](actions/update-prospect.md) | update | Updates an existing prospect in Klenty. |

### Stepwise Metric Engagement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stepwise Metric Engagements](actions/get-stepwise-metric-engagements.md) | read | Retrieves stepwise metric engagements from Klenty. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Add Webhook](actions/add-webhook.md) | create | Creates a webhook in Klenty. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Klenty. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Klenty. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Klenty. |

