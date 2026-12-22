# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-05-08-as-16_1778269016257.png" alt="Vibrato logo" width="28" height="28"> Vibrato: Universal API

Vibrato provides an API for managing AI phone calls, contacts, reusable task templates, and calling campaigns.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vibrato/latest
- **Category:** Support / Contact Center
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getvibrato.com
- **Vendor API docs:** https://docs.getvibrato.com/pages/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vibrato/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Create call](actions/create-call.md) | create | Creates a new call in Vibrato. |
| [Delete call](actions/delete-call.md) | delete | Deletes an existing call from Vibrato. |
| [End call](actions/end-call.md) | update | Ends an existing call in Vibrato. |
| [List calls](actions/list-calls.md) | read | Retrieves a list of calls from Vibrato. |
| [Retrieve call](actions/retrieve-call.md) | read | Retrieves a specific call from Vibrato. |
| [Update call](actions/update-call.md) | update | Updates an existing call in Vibrato. |

### Call Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Get call transcript](actions/get-call-transcript.md) | read | Retrieves the transcript for a specific Vibrato call. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create campaign](actions/create-campaign.md) | create | Creates a new campaign in Vibrato. |
| [Delete campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from Vibrato. |
| [List campaigns](actions/list-campaigns.md) | read | Retrieves a list of campaigns from Vibrato. |
| [Retrieve campaign](actions/retrieve-campaign.md) | read | Retrieves a specific campaign from Vibrato. |
| [Update campaign](actions/update-campaign.md) | update | Updates an existing campaign in Vibrato. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create contact](actions/create-contact.md) | create | Creates a new contact in Vibrato. |
| [Delete contact](actions/delete-contact.md) | delete | Deletes an existing contact from Vibrato. |
| [List contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from Vibrato. |
| [Retrieve contact](actions/retrieve-contact.md) | read | Retrieves a specific contact from Vibrato. |
| [Update contact](actions/update-contact.md) | update | Updates an existing contact in Vibrato. |

### Task Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create task template](actions/create-task-template.md) | create | Creates a new task template in Vibrato. |
| [Create task template from call](actions/create-task-template-from-call.md) | create | Creates a task template from a Vibrato call. |
| [Delete task template](actions/delete-task-template.md) | delete | Deletes an existing task template from Vibrato. |
| [List task templates](actions/list-task-templates.md) | read | Retrieves a list of task templates from Vibrato. |
| [Retrieve task template](actions/retrieve-task-template.md) | read | Retrieves a specific task template from Vibrato. |
| [Update task template](actions/update-task-template.md) | update | Updates an existing task template in Vibrato. |

