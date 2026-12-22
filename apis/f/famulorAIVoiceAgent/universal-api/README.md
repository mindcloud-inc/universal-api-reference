# <img src="https://images.mindcloud.co/apps/icons/favicon-docs-famulor-io-48x48_1778173241207.png" alt="Famulor AI - Voice Agent logo" width="28" height="28"> Famulor AI - Voice Agent: Universal API

Famulor AI - Voice Agent lets teams manage AI phone assistants, calls, campaigns, leads, knowledge bases, phone numbers, chat conversations, SMS, SIP trunks, WhatsApp messaging, and account data through Famulor's REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/famulorAIVoiceAgent/latest
- **Category:** Support / Contact Center
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.famulor.io/en
- **Vendor API docs:** https://docs.famulor.io/en/api-reference/introduction.md

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Call](actions/get-call.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/get-call/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (40)

### Ai Reply

| Action | Operation | Description |
| --- | --- | --- |
| [Generate AI Reply](actions/generate-ai-reply.md) | create | Generates an AI reply in Famulor by customer identifier. |

### Assistant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Assistant](actions/create-assistant.md) | create | Creates a new AI assistant in Famulor. |
| [Delete Assistant](actions/delete-assistant.md) | delete | Deletes an existing AI assistant from Famulor. |
| [Get Outbound Assistants](actions/get-outbound-assistants.md) | read | Retrieves outbound assistants from Famulor. |
| [List Assistants](actions/list-assistants.md) | read | Retrieves assistants from Famulor. |
| [Update Assistant](actions/update-assistant.md) | update | Updates an existing AI assistant in Famulor. |

### Assistant Inbound Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Assistant Inbound Webhook](actions/disable-assistant-inbound-webhook.md) | update | Disables inbound webhook notifications for a Famulor assistant. |
| [Enable Assistant Inbound Webhook](actions/enable-assistant-inbound-webhook.md) | update | Enables inbound webhook notifications for a Famulor assistant. |

### Assistant Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Assistant Webhook](actions/disable-assistant-webhook.md) | update | Disables webhook notifications for a Famulor assistant. |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Call](actions/delete-call.md) | delete | Deletes an existing call from Famulor. |
| [Get Call](actions/get-call.md) | read | Retrieves call details from Famulor. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from Famulor. |
| [Make a Call](actions/make-call.md) | create | Creates a new call in Famulor with a specific assistant. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new outbound campaign in Famulor. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Famulor. |
| [Update Campaign Status](actions/update-campaign-status.md) | update | Starts, pauses, or stops a campaign in Famulor. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create | Creates a new conversation in Famulor. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves conversation history from Famulor. |

### Conversation Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Conversation Message](actions/send-conversation-message.md) | create | Sends a message to a Famulor conversation and returns the reply. |

### Knowledge Base

| Action | Operation | Description |
| --- | --- | --- |
| [Create Knowledge Base](actions/create-knowledge-base.md) | create | Creates a new knowledge base in Famulor. |
| [Delete Knowledge Base](actions/delete-knowledge-base.md) | delete | Deletes an existing knowledge base from Famulor. |
| [Get Knowledge Base](actions/get-knowledge-base.md) | read | Retrieves knowledge base details from Famulor. |
| [List Knowledge Bases](actions/list-knowledge-bases.md) | read | Retrieves knowledge bases from Famulor. |
| [Update Knowledge Base](actions/update-knowledge-base.md) | update | Updates an existing knowledge base in Famulor. |

### Knowledge Base Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Knowledge Base Document](actions/get-knowledge-base-document.md) | read | Retrieves document details from a Famulor knowledge base. |
| [List Knowledge Base Documents](actions/list-knowledge-base-documents.md) | read | Retrieves documents from a Famulor knowledge base. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Available Languages](actions/retrieve-available-languages.md) | read | Retrieves available assistant languages from Famulor. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in Famulor. |
| [Delete Lead](actions/delete-lead.md) | delete | Deletes an existing lead from Famulor. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from Famulor. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in Famulor. |

### Llm Model

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Available Models](actions/retrieve-available-models.md) | read | Retrieves available assistant AI models from Famulor. |

### Mid Call Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mid Call Tool](actions/create-mid-call-tool.md) | create | Creates a new mid-call tool in Famulor. |
| [Delete Mid Call Tool](actions/delete-mid-call-tool.md) | delete | Deletes an existing mid-call tool from Famulor. |
| [Get Mid Call Tool](actions/get-mid-call-tool.md) | read | Retrieves mid-call tool details from Famulor. |
| [List Mid Call Tools](actions/list-mid-call-tools.md) | read | Retrieves mid-call tools from Famulor. |
| [Update Mid Call Tool](actions/update-mid-call-tool.md) | update | Updates an existing mid-call tool in Famulor. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Available Phone Numbers](actions/retrieve-available-phone-numbers.md) | read | Retrieves available phone numbers from Famulor. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Information](actions/get-user-information.md) | read | Retrieves the authenticated user's account details from Famulor. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Available Voices](actions/retrieve-available-voices.md) | read | Retrieves available assistant voices from Famulor. |

