# <img src="https://images.mindcloud.co/apps/icons/docs-bot-ai_1774559043234.png" alt="DocsBot AI logo" width="28" height="28"> DocsBot AI: Universal API

Build and manage DocsBot teams, bots, sources, webhooks, leads, research jobs, and analytics through the DocsBot Admin API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docsBotAI/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://docsbot.ai
- **Vendor API docs:** https://docsbot.ai/documentation/developer

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docsBotAI/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot](actions/create-bot.md) | create | Creates a new bot in DocsBot AI. |
| [Delete Bot](actions/delete-bot.md) | delete | Deletes an existing bot from DocsBot AI. |
| [Get Bot](actions/get-bot.md) | read | Retrieves a bot from DocsBot AI. |
| [List Bots](actions/list-bots.md) | read | Retrieves bots from DocsBot AI. |
| [Update Bot](actions/update-bot.md) | update | Updates an existing bot in DocsBot AI. |

### Bot Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bot Reports](actions/get-bot-reports.md) | read | Retrieves bot reports from DocsBot AI. |

### Bot Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bot Statistics](actions/get-bot-statistics.md) | read | Retrieves bot statistics from DocsBot AI. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Conversation](actions/delete-conversation.md) | delete | Deletes an existing conversation from DocsBot AI. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from DocsBot AI. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from DocsBot AI. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Lead](actions/delete-lead.md) | delete | Deletes an existing lead from DocsBot AI. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from DocsBot AI. |

### Lead Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Leads CSV](actions/export-leads-csv.md) | read | Retrieves a leads CSV export from DocsBot AI. |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Question](actions/delete-question.md) | delete | Deletes a question from DocsBot AI. |
| [List Questions](actions/list-questions.md) | read | Retrieves questions from DocsBot AI. |

### Research Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Research Job](actions/get-research-job.md) | read | Retrieves a research job from DocsBot AI. |
| [List Research Jobs](actions/list-research-jobs.md) | read | Retrieves research jobs from DocsBot AI. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Source](actions/create-source.md) | create | Creates a new source in DocsBot AI. |
| [Delete Source](actions/delete-source.md) | delete | Deletes an existing source from DocsBot AI. |
| [Get Source](actions/get-source.md) | read | Retrieves a source from DocsBot AI. |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from DocsBot AI. |
| [Retry Source Indexing](actions/retry-source-indexing.md) | update | Updates a source to retry indexing in DocsBot AI. |

### Source Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Create Presigned Upload URL](actions/create-presigned-upload-url.md) | read | Retrieves a presigned upload URL from DocsBot AI. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read | Retrieves a team from DocsBot AI. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from DocsBot AI. |
| [Update Team](actions/update-team.md) | update | Updates an existing team in DocsBot AI. |

### Team Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Team Member](actions/invite-team-member.md) | create | Creates a team invite in DocsBot AI. |
| [Respond to Team Invite](actions/respond-to-team-invite.md) | update | Updates a team invite response in DocsBot AI. |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from DocsBot AI. |
| [Update Team Member Role](actions/update-team-member-role.md) | update | Updates a team member role in DocsBot AI. |

### Team Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Team Member or Invite](actions/remove-team-member-or-invite.md) | delete | Deletes a team member or invite from DocsBot AI. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in DocsBot AI. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from DocsBot AI. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from DocsBot AI. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from DocsBot AI. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in DocsBot AI. |

### Webhook Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger Deep Research Webhook Test](actions/trigger-deep-research-webhook-test.md) | create | Triggers a deep research webhook delivery test in DocsBot AI. |
| [Trigger Escalated Conversation Webhook Test](actions/trigger-escalated-conversation-webhook-test.md) | create | Triggers an escalated conversation webhook test in DocsBot AI. |
| [Trigger Lead Webhook Test](actions/trigger-lead-webhook-test.md) | create | Triggers a lead webhook delivery test in DocsBot AI. |
| [Trigger Rated Conversation Webhook Test](actions/trigger-rated-conversation-webhook-test.md) | create | Triggers a rated conversation webhook test in DocsBot AI. |

