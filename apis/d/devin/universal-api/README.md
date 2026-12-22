# Devin: Universal API

AI software engineering agent for creating and managing Devin sessions, knowledge, playbooks, secrets, schedules, and organization resources through the Devin API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/devin/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://devin.ai
- **Vendor API docs:** https://docs.devin.ai/api-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Self](actions/get-self.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/devin/actions/get-self/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [List Session Attachments](actions/list-session-attachments.md) | read | Retrieves session attachments from a Devin session. |

### Knowledge Articles

| Action | Operation | Description |
| --- | --- | --- |
| [Create Knowledge Note](actions/create-knowledge-note.md) | create | Creates a knowledge note in Devin. |
| [Delete Knowledge Note](actions/delete-knowledge-note.md) | delete | Deletes an existing knowledge note from Devin. |
| [Get Knowledge Note](actions/get-knowledge-note.md) | read | Retrieves a knowledge note from Devin. |
| [List Knowledge Notes](actions/list-knowledge-notes.md) | read | Retrieves a list of knowledge notes from Devin. |
| [Update Knowledge Note](actions/update-knowledge-note.md) | update | Updates an existing knowledge note in Devin. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List Session Messages](actions/list-session-messages.md) | read | Retrieves session messages from a Devin session. |
| [Send Session Message](actions/send-session-message.md) | create | Creates a session message in Devin. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Session Insights](actions/generate-session-insights.md) | create | Generates session insights for a Devin session. |
| [Get Session Insights](actions/get-session-insights.md) | read | Retrieves generated session insights from Devin. |

### Runbooks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Playbook](actions/create-playbook.md) | create | Creates a new playbook in Devin. |
| [Delete Playbook](actions/delete-playbook.md) | delete | Deletes an existing playbook from Devin. |
| [Get Playbook](actions/get-playbook.md) | read | Retrieves a playbook record from Devin. |
| [List Playbooks](actions/list-playbooks.md) | read | Retrieves a list of playbooks from Devin. |
| [Update Playbook](actions/update-playbook.md) | update | Updates an existing playbook in Devin. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schedule](actions/create-schedule.md) | create | Creates a new schedule in Devin. |
| [Delete Schedule](actions/delete-schedule.md) | delete | Deletes an existing schedule from Devin. |
| [Get Schedule](actions/get-schedule.md) | read | Retrieves a schedule record from Devin. |
| [List Schedules](actions/list-schedules.md) | read | Retrieves a list of schedules from Devin. |
| [Update Schedule](actions/update-schedule.md) | update | Updates an existing schedule in Devin. |

### Secrets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Secret](actions/create-secret.md) | create | Creates a new secret in Devin. |
| [Delete Secret](actions/delete-secret.md) | delete | Deletes an existing secret from Devin. |
| [List Secrets](actions/list-secrets.md) | read | Retrieves a list of secrets from Devin. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Session](actions/archive-session.md) | update | Archives an existing session in Devin. |
| [Create Session](actions/create-session.md) | create | Creates a new session in Devin. |
| [Get Session](actions/get-session.md) | read | Retrieves a session record from Devin. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves a list of sessions from Devin. |
| [List Sessions With Insights](actions/list-sessions-with-insights.md) | read | Retrieves sessions with insights from Devin. |
| [Terminate Session](actions/terminate-session.md) | delete | Deletes an existing session from Devin. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Append Session Tags](actions/append-session-tags.md) | update | Updates session tags by appending new tags in Devin. |
| [Get Session Tags](actions/get-session-tags.md) | read | Retrieves tags for a session in Devin. |
| [Replace Session Tags](actions/replace-session-tags.md) | update | Updates session tags by replacing them in Devin. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Self](actions/get-self.md) | read | Retrieves the authenticated user from Devin. |

