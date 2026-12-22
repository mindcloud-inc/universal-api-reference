# <img src="https://images.mindcloud.co/apps/icons/images-20_1776193561668.png" alt="Synthflow AI Phone Calling logo" width="28" height="28"> Synthflow AI Phone Calling: Universal API

Manage AI phone-calling workflows in Synthflow, including contacts, agents, calls, simulations, analytics, phone numbers, knowledge bases, and webhook logs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/synthflowAIPhoneCalling/latest
- **Category:** Support / Contact Center
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://synthflow.ai
- **Vendor API docs:** https://docs.synthflow.ai/reference/getting-started-with-your-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/synthflowAIPhoneCalling/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [List Actions](actions/list-actions.md) | read | Retrieves all custom actions from Synthflow. |

### Calls

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call](actions/get-call.md) | read | Retrieves a phone call from Synthflow. |
| [List Calls](actions/list-calls.md) | read | Retrieves all phone calls from Synthflow. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Synthflow. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Synthflow. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from your Synthflow workspace. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves all contacts from your Synthflow workspace. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Synthflow. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Phone Book](actions/create-phone-book.md) | create | Creates a new phone book in Synthflow. |
| [Delete Phone Book](actions/delete-phone-book.md) | delete | Deletes an existing phone book from Synthflow. |
| [List Phone Books](actions/list-phone-books.md) | read | Retrieves all phone books from Synthflow. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Phone Number](actions/get-phone-number.md) | read | Retrieves a phone number from Synthflow. |
| [List Phone Numbers](actions/list-phone-numbers.md) | read | Retrieves all phone numbers from Synthflow. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new voice agent in Synthflow. |
| [Create Phone Book Entry](actions/create-phone-book-entry.md) | create | Creates a new phone book entry in Synthflow. |
| [Create Simulation Case](actions/create-simulation-case.md) | create | Creates a new simulation case in Synthflow. |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an existing voice agent from Synthflow. |
| [Delete Phone Book Entry](actions/delete-phone-book-entry.md) | delete | Deletes an existing phone book entry from Synthflow. |
| [Delete Simulation Case](actions/delete-simulation-case.md) | delete | Deletes an existing simulation case from Synthflow. |
| [Generate Test Cases](actions/generate-test-cases.md) | create | Generates new simulation cases in Synthflow. |
| [Get Agent](actions/get-agent.md) | read | Retrieves a voice agent from Synthflow. |
| [Get Simulation](actions/get-simulation.md) | read | Retrieves a simulation run from Synthflow. |
| [Get Simulation Case](actions/get-simulation-case.md) | read | Retrieves a simulation case from Synthflow. |
| [Get Simulation Session](actions/get-simulation-session.md) | read | Retrieves a simulation session from Synthflow. |
| [List Agents](actions/list-agents.md) | read | Retrieves all voice agents from Synthflow. |
| [List Simulation Cases](actions/list-simulation-cases.md) | read | Retrieves all simulation cases from Synthflow. |
| [List Simulation Cases By Agent](actions/list-simulation-cases-by-agent.md) | read | Retrieves simulation cases for a Synthflow agent. |
| [List Simulation Sessions](actions/list-simulation-sessions.md) | read | Retrieves all simulation sessions from Synthflow. |
| [List Simulations](actions/list-simulations.md) | read | Retrieves all simulation runs from Synthflow. |
| [Start Simulation](actions/start-simulation.md) | create | Starts a new simulation in Synthflow. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing voice agent in Synthflow. |
| [Update Simulation Case](actions/update-simulation-case.md) | update | Updates an existing simulation case in Synthflow. |

### Webhook Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Log](actions/get-webhook-log.md) | read | Retrieves a webhook log from Synthflow. |
| [List Webhook Logs](actions/list-webhook-logs.md) | read | Retrieves all webhook logs from Synthflow. |

