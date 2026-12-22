# <img src="https://images.mindcloud.co/apps/icons/mihu-ai_1775832698645.png" alt="Mihu AI logo" width="28" height="28"> Mihu AI: Universal API

Mihu AI is an AI contact center platform for voice calls, campaigns, contacts, scheduling, tasks, and transcriptions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mihuAI/latest
- **Category:** Support / Contact Center
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mihu.ai
- **Vendor API docs:** https://developers.mihu.ai/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Paginated List of Calls](actions/get-paginated-list-of-calls.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mihuAI/actions/get-paginated-list-of-calls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Create a New Appointment](actions/create-a-new-appointment.md) | create |  |
| [Delete an Appointment](actions/delete-an-appointment.md) | delete |  |
| [Get a Specific Appointment](actions/get-a-specific-appointment.md) | read |  |
| [Get All Appointments (Calendar)](actions/get-all-appointments-calendar.md) | read |  |
| [Update an Appointment](actions/update-an-appointment.md) | update |  |
| [Update Appointment Status](actions/update-appointment-status.md) | update |  |

### Appointment Request

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel an Appointment Request](actions/cancel-an-appointment-request.md) | update |  |
| [Create a New Appointment Request](actions/create-a-new-appointment-request.md) | create |  |
| [Get a Specific Appointment Request](actions/get-a-specific-appointment-request.md) | read |  |
| [Get List of Appointment Requests](actions/get-list-of-appointment-requests.md) | read |  |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Details by UUID](actions/get-call-details-by-uuid.md) | read |  |
| [Get Paginated List of Calls](actions/get-paginated-list-of-calls.md) | read |  |
| [Initiate a New Call](actions/initiate-a-new-call.md) | create |  |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create a New Campaign](actions/create-a-new-campaign.md) | create |  |
| [Delete a Campaign](actions/delete-a-campaign.md) | delete |  |
| [Get Campaign Details](actions/get-campaign-details.md) | read |  |
| [Get Paginated List of Campaigns](actions/get-paginated-list-of-campaigns.md) | read |  |
| [Update a Campaign](actions/update-a-campaign.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tag to Contact](actions/add-tag-to-contact.md) | update |  |
| [Create a New Contact](actions/create-a-new-contact.md) | create |  |
| [Delete a Contact](actions/delete-a-contact.md) | delete |  |
| [Get Contact Details](actions/get-contact-details.md) | read |  |
| [Get Paginated List of Contacts](actions/get-paginated-list-of-contacts.md) | read |  |
| [Remove Tag from Contact](actions/remove-tag-from-contact.md) | update |  |
| [Update a Contact](actions/update-a-contact.md) | update |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Create a New Schedule](actions/create-a-new-schedule.md) | create |  |
| [Get a Specific Schedule](actions/get-a-specific-schedule.md) | read |  |
| [Get All Schedules](actions/get-all-schedules.md) | read |  |
| [Update a Schedule](actions/update-a-schedule.md) | update |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel a Task](actions/cancel-a-task.md) | update |  |
| [Create a New Task](actions/create-a-new-task.md) | create |  |
| [Delete a Task](actions/delete-a-task.md) | delete |  |
| [Get a Specific Task](actions/get-a-specific-task.md) | read |  |
| [Get Paginated List of Tasks](actions/get-paginated-list-of-tasks.md) | read |  |
| [Queue a Task for Execution](actions/queue-a-task-for-execution.md) | update |  |
| [Retry a Failed Task](actions/retry-a-failed-task.md) | update |  |
| [Update a Task](actions/update-a-task.md) | update |  |

### Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Create a New Transcription Request](actions/create-a-new-transcription-request.md) | create |  |
| [Get Full Transcript with Conversation Messages and Evaluations](actions/get-full-transcript-with-conversation-messages-and-evaluations.md) | read |  |
| [Get Transcription by UUID](actions/get-transcription-by-uuid.md) | read |  |

