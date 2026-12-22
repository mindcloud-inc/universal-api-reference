# <img src="https://images.mindcloud.co/apps/icons/insightoai_1774878875436.png" alt="Insighto.ai logo" width="28" height="28"> Insighto.ai: Universal API

Build, manage, and operate AI phone-call and chat agents, assistants, widgets, data sources, intents, contacts, and conversations in Insighto.ai.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/insightoai/latest
- **Category:** Support / Contact Center
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://insighto.ai/
- **Vendor API docs:** https://docs.insighto.ai/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Assistants](actions/list-assistants.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insightoai/actions/list-assistants/run" \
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

### Assistant

| Action | Operation | Description |
| --- | --- | --- |
| [Add Datasource To Assistant](actions/add-datasource-to-assistant.md) | update |  |
| [Add Intent To Assistant](actions/add-intent-to-assistant.md) | update |  |
| [Create Assistant](actions/create-assistant.md) | create |  |
| [Delete Assistant By Id](actions/delete-assistant-by-id.md) | delete |  |
| [Get Assistant By Id](actions/get-assistant-by-id.md) | read |  |
| [List Assistants](actions/list-assistants.md) | read |  |
| [Update Assistant By Id](actions/update-assistant-by-id.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact By Id](actions/get-contact-by-id.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact By Id](actions/update-contact-by-id.md) | update |  |
| [Upsert Contact By Email Or Phone Number](actions/upsert-contact-by-email-or-phone-number.md) | create |  |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation By Id](actions/get-conversation-by-id.md) | read |  |
| [Get Transcript Of A Conversation](actions/get-conversation-transcript.md) | read |  |
| [List Conversations](actions/list-conversations.md) | read |  |
| [Get List Of Conversations By Contact Id](actions/list-conversations-by-contact-id.md) | read |  |

### Data Source

| Action | Operation | Description |
| --- | --- | --- |
| [Add Datasourcefile](actions/add-datasource-file.md) | update |  |
| [Add Datasourcefile Text Blob](actions/add-datasource-text-blob.md) | update |  |
| [Create Data Source](actions/create-data-source.md) | create |  |
| [Delete Datasource By Id](actions/delete-datasource-by-id.md) | delete |  |
| [Get Datasource By Id](actions/get-datasource-by-id.md) | read |  |
| [List Data Sources](actions/list-data-sources.md) | read |  |

### Data Source File

| Action | Operation | Description |
| --- | --- | --- |
| [List Data Source Files For Data Source Id](actions/list-data-source-files-by-datasource-id.md) | read |  |

### Intent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Intent](actions/create-intent.md) | create |  |
| [Get Intent By Id](actions/get-intent-by-id.md) | read |  |
| [List Intents](actions/list-intents.md) | read |  |

### Widget

| Action | Operation | Description |
| --- | --- | --- |
| [Create Widget](actions/create-widget.md) | create |  |
| [Delete Widget By Id](actions/delete-widget-by-id.md) | delete |  |
| [Get Widget By Id](actions/get-widget-by-id.md) | read |  |
| [List Widgets](actions/list-widgets.md) | read |  |
| [Update Widget By Id](actions/update-widget-by-id.md) | update |  |

