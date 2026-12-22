# <img src="https://images.mindcloud.co/apps/icons/retellai-logo_1773349833952.jpeg" alt="Retell AI logo" width="28" height="28"> Retell AI: Universal API

Manage AI voice agents, chats, calls, and phone numbers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/retellAI/latest
- **Category:** Support / Contact Center
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.retellai.com
- **Vendor API docs:** https://docs.retellai.com/api-references

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Voices](actions/list-voices.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/retellAI/actions/list-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Create Phone Call](actions/create-phone-call.md) | create | Creates a phone call in Retell AI. |
| [Create Web Call](actions/create-web-call.md) | create | Creates a web call in Retell AI. |
| [Get Call](actions/get-call.md) | read | Retrieves a call from Retell AI. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from Retell AI. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat](actions/create-chat.md) | create | Creates a chat in Retell AI. |
| [End Chat](actions/end-chat.md) | update | Ends an ongoing chat in Retell AI. |
| [Get Chat](actions/get-chat.md) | read | Retrieves a chat from Retell AI. |
| [List Chat](actions/list-chat.md) | read | Retrieves chats from Retell AI. |

### Chat Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Agent](actions/create-chat-agent.md) | create | Creates a chat agent in Retell AI. |
| [Get Chat Agent](actions/get-chat-agent.md) | read | Retrieves a chat agent from Retell AI. |
| [List Chat Agents](actions/list-chat-agents.md) | read | Retrieves chat agents from Retell AI. |
| [Publish Chat Agent](actions/publish-chat-agent.md) | update | Publishes a chat agent in Retell AI. |
| [Update Chat Agent](actions/update-chat-agent.md) | update | Updates a chat agent in Retell AI. |

### Knowledge Base

| Action | Operation | Description |
| --- | --- | --- |
| [Add Knowledge Base Sources](actions/add-knowledge-base-sources.md) | update | Adds sources to a knowledge base in Retell AI. |
| [Create Knowledge Base](actions/create-knowledge-base.md) | create | Creates a knowledge base in Retell AI. |
| [Get Knowledge Base](actions/get-knowledge-base.md) | read | Retrieves a knowledge base from Retell AI. |
| [List Knowledge Bases](actions/list-knowledge-bases.md) | read | Retrieves knowledge bases from Retell AI. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [Get Phone Number](actions/get-phone-number.md) | read | Retrieves a phone number from Retell AI. |
| [List Phone Numbers](actions/list-phone-numbers.md) | read | Retrieves phone numbers from Retell AI. |
| [Update Phone Number](actions/update-phone-number.md) | update | Updates a phone number in Retell AI. |

### Retell Llm

| Action | Operation | Description |
| --- | --- | --- |
| [Create Retell LLM](actions/create-retell-llm.md) | create | Creates a Retell LLM in Retell AI. |
| [Get Retell LLM](actions/get-retell-llm.md) | read | Retrieves a Retell LLM from Retell AI. |
| [List Retell LLMs](actions/list-retell-llms.md) | read | Retrieves Retell LLMs from Retell AI. |
| [Update Retell LLM](actions/update-retell-llm.md) | update | Updates a Retell LLM in Retell AI. |

### Voice

| Action | Operation | Description |
| --- | --- | --- |
| [List Voices](actions/list-voices.md) | read | Retrieves voices from Retell AI. |

### Voice Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Voice Agent](actions/create-voice-agent.md) | create | Creates a voice agent in Retell AI. |
| [Get Voice Agent](actions/get-voice-agent.md) | read | Retrieves a voice agent from Retell AI. |
| [List Voice Agents](actions/list-voice-agents.md) | read | Retrieves voice agents from Retell AI. |
| [Publish Agent](actions/publish-agent.md) | update | Publishes a voice agent in Retell AI. |
| [Update Voice Agent](actions/update-voice-agent.md) | update | Updates a voice agent in Retell AI. |

