# <img src="https://images.mindcloud.co/apps/icons/e-gain_1775040355423.png" alt="eGain logo" width="28" height="28"> eGain: Universal API

eGain Conversation Manager APIs for managing authentications, client applications, participants, channels, orchestrations, and accounts through eGain's server-to-server OAuth2 contract.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eGain/latest
- **Category:** Support / Contact Center
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.egain.com
- **Vendor API docs:** https://apidev.egain.com/api-catalog/conversation-conversationmgr/api-bundled/overview/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Authentications](actions/list-authentications.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGain/actions/list-authentications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new account in eGain. |
| [Delete Account](actions/delete-account.md) | delete | Deletes an existing account from eGain. |
| [Get Account](actions/get-account.md) | read | Retrieves an account from eGain. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves a list of accounts from eGain. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in eGain. |

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Asset](actions/create-asset.md) | create | Creates an asset upload URL in eGain. |
| [Delete Asset](actions/delete-asset.md) | delete | Deletes an existing asset from eGain. |
| [Get Asset](actions/get-asset.md) | read | Retrieves an asset download URL from eGain. |

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Create Authentication](actions/create-authentication.md) | create | Creates a new authentication in eGain. |
| [Delete Authentication](actions/delete-authentication.md) | delete | Deletes an existing authentication from eGain. |
| [Get Authentication](actions/get-authentication.md) | read | Retrieves an authentication from eGain. |
| [List Authentications](actions/list-authentications.md) | read | Retrieves a list of authentications from eGain. |
| [Update Authentication](actions/update-authentication.md) | update | Updates an existing authentication in eGain. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel](actions/create-channel.md) | create | Creates a new channel in eGain. |
| [Delete Channel](actions/delete-channel.md) | delete | Deletes an existing channel from eGain. |
| [Get Channel](actions/get-channel.md) | read | Retrieves a channel from eGain. |
| [List Channels](actions/list-channels.md) | read | Retrieves a list of channels from eGain. |
| [Update Channel](actions/update-channel.md) | update | Updates an existing channel in eGain. |

### Client Application

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client Application](actions/create-client-application.md) | create | Creates a new client application in eGain. |
| [Delete Client Application](actions/delete-client-application.md) | delete | Deletes an existing client application from eGain. |
| [Get Client Application](actions/get-client-application.md) | read | Retrieves a client application from eGain. |
| [List Client Applications](actions/list-client-applications.md) | read | Retrieves a list of client applications from eGain. |
| [Update Client Application](actions/update-client-application.md) | update | Updates an existing client application in eGain. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from eGain. |

### Conversation Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message](actions/send-message.md) | create | Sends conversation messages in eGain Conversation Hub. |

### Orchestration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Orchestration](actions/create-orchestration.md) | create | Creates a new orchestration in eGain. |
| [Delete Orchestration](actions/delete-orchestration.md) | delete | Deletes an existing orchestration from eGain. |
| [Get Orchestration](actions/get-orchestration.md) | read | Retrieves an orchestration from eGain. |
| [List Orchestrations](actions/list-orchestrations.md) | read | Retrieves a list of orchestrations from eGain. |
| [Update Orchestration](actions/update-orchestration.md) | update | Updates an existing orchestration in eGain. |

### Participant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Participant](actions/create-participant.md) | create | Creates a new participant in eGain. |
| [Delete Participant](actions/delete-participant.md) | delete | Deletes an existing participant from eGain. |
| [Get Participant](actions/get-participant.md) | read | Retrieves a participant from eGain. |
| [List Participants](actions/list-participants.md) | read | Retrieves a list of participants from eGain. |
| [Update Participant](actions/update-participant.md) | update | Updates an existing participant in eGain. |

