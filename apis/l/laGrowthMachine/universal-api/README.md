# LaGrowthMachine: Universal API

Multichannel outbound sales automation platform for campaigns, leads, audiences, inbox workflows, and prospecting operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/laGrowthMachine/latest
- **Category:** Marketing
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lagrowthmachine.com/
- **Vendor API docs:** https://documenter.getpostman.com/view/2071164/TVCmSkH2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Members](actions/list-members.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/laGrowthMachine/actions/list-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Audience

| Action | Operation | Description |
| --- | --- | --- |
| [Create Audience from LinkedIn URL](actions/create-audience-from-linked-in-url.md) | create | Creates an audience in LaGrowthMachine from a LinkedIn URL. |
| [List Audiences](actions/list-audiences.md) | read | Retrieves audiences from LaGrowthMachine. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from LaGrowthMachine. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from LaGrowthMachine. |

### Campaign Lead Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Lead Stats](actions/get-campaign-lead-stats.md) | read | Retrieves campaign lead stats from LaGrowthMachine. |

### Campaign Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Stats](actions/get-campaign-stats.md) | read | Retrieves campaign stats from LaGrowthMachine. |

### Conversation Note

| Action | Operation | Description |
| --- | --- | --- |
| [Edit Inbox Conversation Note](actions/edit-inbox-conversation-note.md) | update | Updates an inbox conversation note in LaGrowthMachine. |

### Identity

| Action | Operation | Description |
| --- | --- | --- |
| [List Identities](actions/list-identities.md) | read | Retrieves identities from LaGrowthMachine. |

### Inbox Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Email Message](actions/send-email-message.md) | create | Sends an email message to a lead in LaGrowthMachine. |
| [Send LinkedIn Message](actions/send-linked-in-message.md) | create | Sends a LinkedIn message to a lead in LaGrowthMachine. |

### Inbox Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inbox Webhook](actions/create-inbox-webhook.md) | create | Creates an inbox webhook in LaGrowthMachine. |
| [Delete Inbox Webhook](actions/delete-inbox-webhook.md) | delete | Deletes an inbox webhook from LaGrowthMachine. |
| [List Inbox Webhooks](actions/list-inbox-webhooks.md) | read | Retrieves inbox webhooks from LaGrowthMachine. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Lead](actions/create-or-update-lead.md) | update | Creates or updates a lead in LaGrowthMachine. |
| [Remove Lead from Audiences](actions/remove-lead-from-audiences.md) | update | Removes a lead from audiences in LaGrowthMachine. |
| [Search Leads](actions/search-leads.md) | read | Finds leads in LaGrowthMachine. |
| [Update Lead Status](actions/update-lead-status.md) | update | Updates a lead's status in LaGrowthMachine. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Members](actions/list-members.md) | read | Retrieves members from LaGrowthMachine. |

