# <img src="https://images.mindcloud.co/apps/icons/lemlist_1773235908800.png" alt="lemlist logo" width="28" height="28"> lemlist: Universal API

Find leads and automate multichannel outreach with lemlist

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lemlist/latest
- **Category:** Marketing
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lemlist.com
- **Vendor API docs:** https://developer.lemlist.com/api-reference/getting-started/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Team Credits](actions/get-team-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lemlist/actions/get-team-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read | Retrieves your activity records from lemlist. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in lemlist. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a specific campaign from lemlist. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves your campaign list from lemlist. |
| [Pause Campaign](actions/pause-campaign.md) | update | Pauses an existing campaign in lemlist. |
| [Start Campaign](actions/start-campaign.md) | update | Starts an existing campaign in lemlist. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in lemlist. |

### Campaign Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Stats](actions/get-campaign-stats.md) | read | Retrieves statistics for a lemlist campaign. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Email](actions/send-email.md) | create | Sends an email from lemlist inbox. |

### Inbox Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [List Inboxes](actions/list-inboxes.md) | read | Retrieves your inbox conversations from lemlist. |

### Inbox Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Messages](actions/list-contact-messages.md) | read | Retrieves contact messages from lemlist inbox. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead in Campaign](actions/create-lead-in-campaign.md) | create | Creates a new lead in a lemlist campaign. |
| [Get Lead by Email](actions/get-lead-by-email.md) | read | Finds a lead in lemlist by email address. |
| [List Campaign Leads](actions/list-campaign-leads.md) | read | Retrieves leads from a lemlist campaign. |
| [Mark Lead as Interested in Campaign](actions/mark-lead-as-interested-in-campaign.md) | update | Marks a lead as interested in a lemlist campaign. |
| [Mark Lead as Not Interested in Campaign](actions/mark-lead-as-not-interested-in-campaign.md) | update | Marks a lead as not interested in a lemlist campaign. |
| [Pause Lead](actions/pause-lead.md) | update | Pauses an existing lead in lemlist. |
| [Resume Paused Lead](actions/resume-paused-lead.md) | update | Resumes a paused lead in lemlist. |
| [Update Lead in a Campaign](actions/update-lead-in-a-campaign.md) | update | Updates an existing lead in a lemlist campaign. |

### Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Sequences](actions/list-campaign-sequences.md) | read | Retrieves sequences from a lemlist campaign. |

### Team Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Credits](actions/get-team-credits.md) | read | Retrieves your team credits from lemlist. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Add Webhook](actions/add-webhook.md) | create | Creates a new webhook in lemlist. |

