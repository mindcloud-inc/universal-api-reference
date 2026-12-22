# <img src="https://images.mindcloud.co/apps/icons/orbit-aiforms_1774989608712.png" alt="Orbit AI (Forms) logo" width="28" height="28"> Orbit AI (Forms): Universal API

Create forms, manage submissions, schedule meetings, and run sequences

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/orbitAIForms/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://orbitforms.ai
- **Vendor API docs:** https://docs.orbitforms.ai/developers/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orbitAIForms/actions/list-forms/run" \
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

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Meeting](actions/create-meeting.md) | create |  |

### Availability Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Availability Schedule](actions/get-availability-schedule.md) | read |  |
| [List Availability Schedules](actions/list-availability-schedules.md) | read |  |

### Calendar Availability

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Time Slots](actions/list-available-time-slots.md) | read |  |

### Event Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scheduling Page Event Type](actions/create-scheduling-page-event-type.md) | create |  |
| [Delete Scheduling Page Event Type](actions/delete-scheduling-page-event-type.md) | delete |  |
| [Get Scheduling Page Event Type](actions/get-scheduling-page-event-type.md) | read |  |
| [List Scheduling Page Event Types](actions/list-scheduling-page-event-types.md) | read |  |
| [Update Scheduling Page Event Type](actions/update-scheduling-page-event-type.md) | update |  |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create |  |
| [Delete Form](actions/delete-form.md) | delete |  |
| [Get Form](actions/get-form.md) | read |  |
| [List Forms](actions/list-forms.md) | read |  |
| [Update Form](actions/update-form.md) | update |  |

### Form Submission

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Submissions](actions/list-form-submissions.md) | read |  |

### Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Meeting](actions/get-meeting.md) | read |  |
| [List Meetings](actions/list-meetings.md) | read |  |
| [Update Meeting](actions/update-meeting.md) | update |  |

### Scheduling Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scheduling Page](actions/create-scheduling-page.md) | create |  |
| [Delete Scheduling Page](actions/delete-scheduling-page.md) | delete |  |
| [Get Scheduling Page](actions/get-scheduling-page.md) | read |  |
| [List Scheduling Pages](actions/list-scheduling-pages.md) | read |  |
| [Update Scheduling Page](actions/update-scheduling-page.md) | update |  |

### Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sequence](actions/create-sequence.md) | create |  |
| [Delete Sequence](actions/delete-sequence.md) | delete |  |
| [Get Sequence](actions/get-sequence.md) | read |  |
| [List Sequences](actions/list-sequences.md) | read |  |
| [Update Sequence](actions/update-sequence.md) | update |  |

### Sequence Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact to Sequence](actions/add-contact-to-sequence.md) | create |  |
| [Remove Contact from Sequence](actions/remove-contact-from-sequence.md) | delete |  |

