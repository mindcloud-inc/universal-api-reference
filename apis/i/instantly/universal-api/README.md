# <img src="https://images.mindcloud.co/apps/icons/instantly_1777312158173.png" alt="Instantly logo" width="28" height="28"> Instantly: Universal API

Manage outreach campaigns, leads, accounts, and workspace settings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/instantly/latest
- **Category:** Marketing
- **Actions:** 48
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://instantly.ai
- **Vendor API docs:** https://developer.instantly.ai/llms.txt

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Workspace](actions/get-current-workspace.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantly/actions/get-current-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (48)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Instantly. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves your sending accounts from Instantly. |
| [Pause Account](actions/pause-account.md) | update | Pauses an account in Instantly. |
| [Resume Account](actions/resume-account.md) | update | Resumes an account in Instantly. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in Instantly. |

### Account Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Account Analytics](actions/get-daily-account-analytics.md) | read | Get analytics for the specified sender accounts. Useful for tracking daily sending activity across your accounts. |

### Account Vitals

| Action | Operation | Description |
| --- | --- | --- |
| [Test Account Vitals](actions/test-account-vitals.md) | read | Retrieves account vitals test results from Instantly. |

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new sender account in Instantly. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Campaign](actions/activate-campaign.md) | update | Activates a campaign in Instantly. |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Instantly. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Instantly. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Instantly. |
| [Pause Campaign](actions/pause-campaign.md) | update | Pauses a campaign in Instantly. |
| [Search Campaigns By Contact](actions/search-campaigns-by-contact.md) | read | Finds campaigns in Instantly by contact. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Instantly. |

### Campaign Analytics Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Analytics Overview](actions/get-campaign-analytics-overview.md) | read | Retrieves campaign analytics overview from Instantly. |

### Daily Campaign Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Campaign Analytics](actions/get-daily-campaign-analytics.md) | read | Retrieves daily campaign analytics from Instantly. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Email](actions/delete-email.md) | delete | Deletes an email from Instantly. |
| [Forward Email](actions/forward-email.md) | create | Forwards an email in Instantly. |
| [Get Email](actions/get-email.md) | read | Retrieves an email from Instantly. |
| [Get Unread Email Count](actions/get-unread-email-count.md) | read | Retrieves unread email counts from Instantly. |
| [List Emails](actions/list-emails.md) | read | Retrieves emails from Instantly. |
| [Mark Email Thread As Read](actions/mark-email-thread-as-read.md) | update | Marks an email thread as read in Instantly. |
| [Reply To Email](actions/reply-to-email.md) | create | Replies to an email in Instantly. |
| [Send Test Email](actions/send-test-email.md) | create | Sends a test email from Instantly. |
| [Update Email](actions/update-email.md) | update | Updates an existing email in Instantly. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Add Leads To Campaign Or List](actions/add-leads-to-campaign-or-list.md) | create | Adds leads to a campaign or list in Instantly. |
| [Bulk Assign Leads](actions/bulk-assign-leads.md) | update | Assigns leads to users in Instantly. |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in Instantly. |
| [Delete Lead](actions/delete-lead.md) | delete | Deletes an existing lead from Instantly. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from Instantly. |
| [List Leads](actions/list-leads.md) | read | Retrieve leads from your Instantly workspace with advanced search filters. |
| [Merge Leads](actions/merge-leads.md) | update | Merges two leads in Instantly. |
| [Move Leads](actions/move-leads.md) | update | Moves leads to a campaign or list in Instantly. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in Instantly. |
| [Update Lead Interest Status](actions/update-lead-interest-status.md) | update | Updates a lead interest status in Instantly. |

### Lead List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead List](actions/create-lead-list.md) | create | Creates a new lead list in Instantly. |
| [Get Lead List](actions/get-lead-list.md) | read | Retrieves a lead list from Instantly. |
| [List Lead Lists](actions/list-lead-lists.md) | read | Retrieves lead lists from Instantly. |
| [Update Lead List](actions/update-lead-list.md) | update | Updates an existing lead list in Instantly. |

### Lead List Verification Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lead List Verification Stats](actions/get-lead-list-verification-stats.md) | read | Retrieves lead list verification stats from Instantly. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Instantly. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Instantly. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Instantly. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Instantly. |
| [Resume Webhook](actions/resume-webhook.md) | update | Resumes a webhook in Instantly. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Instantly. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Workspace](actions/get-current-workspace.md) | read | Retrieves the current workspace from Instantly. |

