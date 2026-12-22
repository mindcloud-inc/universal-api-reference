# <img src="https://images.mindcloud.co/apps/icons/1722190046010-bd1a05f5a5309646_1773693562653.png" alt="Vapi logo" width="28" height="28"> Vapi: Universal API

Manage Vapi assistants, calls, chats, tools, files, sessions, squads, and campaigns with the Vapi management API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vapi/latest
- **Category:** Support / Contact Center
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vapi.ai
- **Vendor API docs:** https://docs.vapi.ai/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Assistants](actions/list-assistants.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vapi/actions/list-assistants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Assistant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Assistant](actions/create-assistant.md) | create | Creates a new assistant in Vapi. |
| [Delete Assistant](actions/delete-assistant.md) | delete | Deletes an existing assistant from Vapi. |
| [Get Assistant](actions/get-assistant.md) | read | Retrieves an assistant from Vapi by ID. |
| [List Assistants](actions/list-assistants.md) | read | Retrieves a list of assistants from Vapi. |
| [Update Assistant](actions/update-assistant.md) | update | Updates an existing assistant in Vapi. |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Create Call](actions/create-call.md) | create | Creates a new call in Vapi. |
| [Delete Call](actions/delete-call.md) | delete | Deletes an existing call from Vapi. |
| [Get Call](actions/get-call.md) | read | Retrieves a call from Vapi by ID. |
| [List Calls](actions/list-calls.md) | read | Retrieves a list of calls from Vapi. |
| [Update Call](actions/update-call.md) | update | Updates an existing call in Vapi. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Vapi. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from Vapi. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Vapi by ID. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves a list of campaigns from Vapi. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Vapi. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat](actions/create-chat.md) | create | Creates a new chat in Vapi. |
| [Delete Chat](actions/delete-chat.md) | delete | Deletes an existing chat from Vapi. |
| [Get Chat](actions/get-chat.md) | read | Retrieves a chat from Vapi by ID. |
| [List Chats](actions/list-chats.md) | read | Retrieves a list of chats from Vapi. |

### Chat Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Response](actions/create-chat-response.md) | create | Creates an OpenAI-compatible chat response in Vapi. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from Vapi. |
| [Get File](actions/get-file.md) | read | Retrieves a file from Vapi by ID. |
| [List Files](actions/list-files.md) | read | Retrieves a list of files from Vapi. |
| [Update File](actions/update-file.md) | update | Updates an existing file in Vapi. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to the Vapi knowledge base. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create | Creates a new session in Vapi. |
| [Delete Session](actions/delete-session.md) | delete | Deletes an existing session from Vapi. |
| [Get Session](actions/get-session.md) | read | Retrieves a session from Vapi by ID. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves a list of sessions from Vapi. |
| [Update Session](actions/update-session.md) | update | Updates an existing session in Vapi. |

### Squad

| Action | Operation | Description |
| --- | --- | --- |
| [Create Squad](actions/create-squad.md) | create | Creates a new squad in Vapi. |
| [Delete Squad](actions/delete-squad.md) | delete | Deletes an existing squad from Vapi. |
| [Get Squad](actions/get-squad.md) | read | Retrieves a squad from Vapi by ID. |
| [List Squads](actions/list-squads.md) | read | Retrieves a list of squads from Vapi. |
| [Update Squad](actions/update-squad.md) | update | Updates an existing squad in Vapi. |

### Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tool](actions/create-tool.md) | create | Creates a new tool in Vapi. |
| [Delete Tool](actions/delete-tool.md) | delete | Deletes an existing tool from Vapi. |
| [Get Tool](actions/get-tool.md) | read | Retrieves a tool from Vapi by ID. |
| [List Tools](actions/list-tools.md) | read | Retrieves a list of tools from Vapi. |
| [Update Tool](actions/update-tool.md) | update | Updates an existing tool in Vapi. |

