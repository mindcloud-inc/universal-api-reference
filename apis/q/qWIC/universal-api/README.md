# <img src="https://images.mindcloud.co/apps/icons/qwic_1774981130769.png" alt="QWIC logo" width="28" height="28"> QWIC: Universal API

Automate sales, support, and marketing conversations with AI chatbots

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/qWIC/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.qwic.ai
- **Vendor API docs:** https://qwic-1.gitbook.io/help/building-agents/integrations/public-apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Fetch Bot Flow](actions/fetch-bot-flow.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qWIC/actions/fetch-bot-flow/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": 1
  }
}'
```

## Actions (23)

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot](actions/create-bot.md) | create | Creates a new bot in QWIC. |
| [Deploy Bot Flow](actions/deploy-bot-flow.md) | update | Deploys a flow for a QWIC bot. |
| [Fetch Bot Flow](actions/fetch-bot-flow.md) | read | Retrieves the flow for a QWIC bot. |
| [List Bots](actions/list-bots.md) | read | Retrieves bots from a QWIC account. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contacts](actions/create-contacts.md) | create | Creates contacts in QWIC. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Close Conversation](actions/close-conversation.md) | update | Closes a QWIC conversation. |
| [Create SMS Conversation](actions/create-sms-conversation.md) | create | Creates an SMS conversation in QWIC. |
| [Create WhatsApp Conversation](actions/create-whats-app-conversation.md) | create | Creates a WhatsApp conversation in QWIC. |
| [Reassign Conversation To Agent](actions/reassign-conversation-to-agent.md) | update | Reassigns a QWIC conversation to an agent. |
| [Reassign Conversation To Team](actions/reassign-conversation-to-team.md) | update | Reassigns a QWIC conversation to a team. |
| [Send Agent Response to Conversation](actions/send-agent-response-to-conversation.md) | update | Sends an agent response to a QWIC conversation. |
| [Send Visitor Response](actions/send-visitor-response.md) | update | Sends a visitor response to a QWIC conversation. |
| [Start API Conversation](actions/start-api-conversation.md) | create | Starts a conversation in QWIC through the API. |
| [Update Conversation Variables](actions/update-conversation-variables.md) | update | Updates variables for a QWIC conversation. |

### Events Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Set Events Webhook URL](actions/set-events-webhook-url.md) | update | Updates the events webhook URL in QWIC. |

### Knowledge Base

| Action | Operation | Description |
| --- | --- | --- |
| [Add Knowledge Base Domain Data Source](actions/add-knowledge-base-domain-data-source.md) | create | Adds a domain data source to a QWIC knowledge base. |
| [Add Knowledge Base Individual URL Data Sources](actions/add-knowledge-base-individual-url-data-sources.md) | create | Adds webpage data sources to a QWIC knowledge base. |
| [Add Knowledge Base Text or File Data Sources](actions/add-knowledge-base-text-or-file-data-sources.md) | create | Adds text or file data sources to a QWIC knowledge base. |
| [Create Knowledge Base](actions/create-knowledge-base.md) | create | Creates a new knowledge base in QWIC. |
| [Fetch Knowledge Base Details](actions/fetch-knowledge-base-details.md) | read | Retrieves details for a QWIC knowledge base. |
| [Get Data Source Training Status](actions/get-data-source-training-status.md) | read | Retrieves training status for a QWIC data source. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read |  |

