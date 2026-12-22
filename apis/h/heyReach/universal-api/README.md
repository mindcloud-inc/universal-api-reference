# <img src="https://images.mindcloud.co/apps/icons/images_1773419719671.jpeg" alt="Hey Reach logo" width="28" height="28"> Hey Reach: Universal API

Manage LinkedIn outreach campaigns, conversations, lists, leads, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/heyReach/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.heyreach.io/
- **Vendor API docs:** https://documenter.getpostman.com/view/23808049/2sA2xb5F75

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List LinkedIn Accounts](actions/list-linked-in-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/list-linked-in-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Add Leads To Campaign](actions/add-leads-to-campaign.md) | update | Adds leads to a campaign in Hey Reach. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Hey Reach. |
| [List Campaign Leads](actions/list-campaign-leads.md) | read | Retrieves leads from a Hey Reach campaign. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Hey Reach. |
| [List Campaigns For Lead](actions/list-campaigns-for-lead.md) | read | Retrieves campaigns for a lead in Hey Reach. |
| [Pause Campaign](actions/pause-campaign.md) | update | Pauses a campaign in Hey Reach. |
| [Resume Campaign](actions/resume-campaign.md) | update | Resumes a campaign in Hey Reach. |
| [Stop Lead In Campaign](actions/stop-lead-in-campaign.md) | update | Stops a lead in a Hey Reach campaign. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a LinkedIn conversation from Hey Reach. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves LinkedIn conversations from Hey Reach. |
| [Send Message](actions/send-message.md) | create | Sends a message to a LinkedIn conversation in Hey Reach. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Add Lead Tags](actions/add-lead-tags.md) | update | Adds tags to a lead in Hey Reach. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from Hey Reach by LinkedIn profile URL. |
| [Get Lead Tags](actions/get-lead-tags.md) | read | Retrieves tags for a lead in Hey Reach. |
| [Replace Lead Tags](actions/replace-lead-tags.md) | update | Replaces tags for a lead in Hey Reach. |

### Lead Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead Tags](actions/create-lead-tags.md) | create | Creates lead tags in Hey Reach. |

### Linkedin Account

| Action | Operation | Description |
| --- | --- | --- |
| [List LinkedIn Accounts](actions/list-linked-in-accounts.md) | read | Retrieves LinkedIn accounts from Hey Reach. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Add Leads To List](actions/add-leads-to-list.md) | update | Adds leads to a list in Hey Reach. |
| [Create Empty List](actions/create-empty-list.md) | create | Creates an empty lead or company list in Hey Reach. |
| [Get List](actions/get-list.md) | read | Retrieves a lead or company list from Hey Reach. |
| [List Companies In List](actions/list-companies-in-list.md) | read | Retrieves companies from a Hey Reach list. |
| [List Leads In List](actions/list-leads-in-list.md) | read | Retrieves leads from a Hey Reach list. |
| [List Lists](actions/list-lists.md) | read | Retrieves lead and company lists from Hey Reach. |
| [List Lists For Lead](actions/list-lists-for-lead.md) | read | Retrieves lists for a lead in Hey Reach. |

### Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Overall Stats](actions/get-overall-stats.md) | read | Retrieves overall stats from Hey Reach. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Hey Reach. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Hey Reach. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Hey Reach. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Hey Reach. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Hey Reach. |

