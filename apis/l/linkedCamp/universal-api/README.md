# <img src="https://images.mindcloud.co/apps/icons/linkedcamp-icon_1776781405673.png" alt="LinkedCamp logo" width="28" height="28"> LinkedCamp: Universal API

LinkedCamp is a LinkedIn and email outreach automation platform for creating and running prospecting campaigns.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/linkedCamp/latest
- **Category:** Marketing
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://linkedcamp.com
- **Vendor API docs:** https://api.linkedcamp.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account API Token](actions/get-account-api-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedCamp/actions/get-account-api-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountEmail": "ava@example.com"
  }
}'
```

## Actions (31)

### Api Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account API Token](actions/get-account-api-token.md) | read |  |
| [Get User Token](actions/get-user-token.md) | read |  |

### Blacklist Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Add Blacklist Entry](actions/add-blacklist-entry.md) | create |  |
| [List Blacklist Entries](actions/list-blacklist-entries.md) | read |  |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create |  |
| [Create Connect Campaign](actions/create-connect-campaign.md) | create |  |
| [Create Email Campaign](actions/create-email-campaign.md) | create |  |
| [Create InMail Campaign](actions/create-inmail-campaign.md) | create |  |
| [Create Message Campaign](actions/create-message-campaign.md) | create |  |
| [Get Campaign](actions/get-campaign.md) | read |  |
| [List Campaigns](actions/list-campaigns.md) | read |  |
| [Update Campaign Status](actions/update-campaign-status.md) | update |  |

### Campaign Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Stats](actions/get-campaign-stats.md) | read |  |

### Conversation Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation Messages](actions/get-conversation-messages.md) | read |  |
| [Send Conversation Message](actions/send-conversation-message.md) | create |  |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Add Leads To Campaign](actions/add-leads-to-campaign.md) | create |  |
| [Get Lead](actions/get-lead.md) | read |  |
| [List Campaign Leads](actions/list-campaign-leads.md) | read |  |
| [Update Lead](actions/update-lead.md) | update |  |
| [Update Lead Campaign Status](actions/update-lead-campaign-status.md) | update |  |

### Sub-account

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Sub-Account](actions/cancel-sub-account.md) | delete |  |
| [Pause Sub-Account](actions/pause-sub-account.md) | update |  |
| [Register Sub-Account](actions/register-sub-account.md) | create |  |
| [Resume Sub-Account](actions/resume-sub-account.md) | update |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create |  |
| [List Tags](actions/list-tags.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

