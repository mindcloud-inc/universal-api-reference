# <img src="https://images.mindcloud.co/apps/icons/images-19_1774903577688.jpeg" alt="Fluents logo" width="28" height="28"> Fluents: Universal API

Build and manage Fluents voice AI resources including agents, calls, phone numbers, prompts, voices, actions, webhooks, and account connections. Validated against a Fluents tenant with a UI-created API key connection.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fluents/latest
- **Category:** Support / Contact Center
- **Actions:** 42
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fluents.ai
- **Vendor API docs:** https://docs.fluents.ai/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agents](actions/list-agents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fluents/actions/list-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (42)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Action](actions/create-action.md) | create | Creates a new action in Fluents. |
| [Delete Action](actions/delete-action.md) | delete | Deletes an existing action from Fluents. |
| [Get Action](actions/get-action.md) | read | Retrieves an action from your Fluents account. |
| [List Actions](actions/list-actions.md) | read | Retrieves actions from your Fluents account. |
| [Update Action](actions/update-action.md) | update | Updates an existing action in Fluents. |

### Calls

| Action | Operation | Description |
| --- | --- | --- |
| [Create Call](actions/create-call.md) | create | Creates a new call in Fluents. |
| [End Call](actions/end-call.md) | update | Ends an active call in Fluents. |
| [Get Call](actions/get-call.md) | read | Retrieves a call from your Fluents account. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from your Fluents account. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account Connection](actions/create-account-connection.md) | create | Creates a new account connection in Fluents. |
| [Get Account Connection](actions/get-account-connection.md) | read | Retrieves an account connection from Fluents. |
| [List Account Connections](actions/list-account-connections.md) | read | Retrieves account connections from your Fluents account. |
| [Update Account Connection](actions/update-account-connection.md) | update | Updates an existing account connection in Fluents. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Buy Number](actions/buy-number.md) | create | Creates a new phone number purchase in Fluents. |
| [Cancel Number](actions/cancel-number.md) | delete | Cancels an existing phone number from Fluents. |
| [Detach Number](actions/detach-number.md) | update | Detaches a phone number in Fluents. |
| [Get Number](actions/get-number.md) | read | Retrieves a phone number from Fluents. |
| [Link Number](actions/link-number.md) | update | Links a phone number in Fluents. |
| [List Available Numbers](actions/list-available-numbers.md) | read | Retrieves available phone numbers from Fluents. |
| [List Numbers](actions/list-numbers.md) | read | Retrieves phone numbers from your Fluents account. |
| [Update Number](actions/update-number.md) | update | Updates an existing phone number in Fluents. |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recording](actions/get-recording.md) | read | Retrieves a call recording from Fluents. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Prompt](actions/create-prompt.md) | create | Creates a new prompt in Fluents. |
| [Delete Prompt](actions/delete-prompt.md) | delete | Deletes an existing prompt from Fluents. |
| [Get Prompt](actions/get-prompt.md) | read | Retrieves a prompt from your Fluents account. |
| [List Prompts](actions/list-prompts.md) | read | Retrieves prompts from your Fluents account. |
| [Update Prompt](actions/update-prompt.md) | update | Updates an existing prompt in Fluents. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new agent in Fluents. |
| [Create Voice](actions/create-voice.md) | create | Creates a new voice in Fluents. |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an existing agent from Fluents. |
| [Delete Voice](actions/delete-voice.md) | delete | Deletes an existing voice from Fluents. |
| [Get Agent](actions/get-agent.md) | read | Retrieves an agent from your Fluents account. |
| [Get Voice](actions/get-voice.md) | read | Retrieves a voice from your Fluents account. |
| [List Agents](actions/list-agents.md) | read | Retrieves agents from your Fluents account. |
| [List Voices](actions/list-voices.md) | read | Retrieves voices from your Fluents account. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing agent in Fluents. |
| [Update Voice](actions/update-voice.md) | update | Updates an existing voice in Fluents. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Fluents. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Fluents. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from your Fluents account. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from your Fluents account. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Fluents. |

