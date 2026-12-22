# <img src="https://images.mindcloud.co/apps/icons/images-2_1773401395269.png" alt="Livestorm logo" width="28" height="28"> Livestorm: Universal API

Livestorm: manage webinars, virtual events, sessions, registrants, people, hosts, and webhooks from the Livestorm Public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/livestorm/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://livestorm.co
- **Vendor API docs:** https://developers.livestorm.co/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Authentication](actions/test-authentication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/livestorm/actions/test-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Test Authentication](actions/test-authentication.md) | read | Tests authentication with the Livestorm API. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in Livestorm. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from Livestorm. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Livestorm. |
| [List Events](actions/list-events.md) | read | Retrieves events from Livestorm. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in Livestorm. |

### Event Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Person](actions/get-event-person.md) | read | Retrieves an event person from Livestorm. |
| [List Event People](actions/list-event-people.md) | read | Retrieves people for an event from Livestorm. |

### Event Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Event Tag](actions/assign-event-tag.md) | create | Assigns a tag to an event in Livestorm. |
| [Remove Event Tag](actions/remove-event-tag.md) | delete | Removes a tag from an event in Livestorm. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job](actions/get-job.md) | read | Retrieves a job from Livestorm. |

### People Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [List People Attributes](actions/list-people-attributes.md) | read | Retrieves people attributes from Livestorm. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person](actions/get-person.md) | read | Retrieves a person from Livestorm. |
| [List People](actions/list-people.md) | read | Retrieves people from Livestorm. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Session](actions/create-event-session.md) | create | Creates a new session for an event in Livestorm. |
| [Delete Session](actions/delete-session.md) | delete | Deletes an existing session from Livestorm. |
| [Get Session](actions/get-session.md) | read | Retrieves a session from Livestorm. |
| [List Event Sessions](actions/list-event-sessions.md) | read | Retrieves sessions for an event from Livestorm. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves sessions from Livestorm. |
| [Update Session](actions/update-session.md) | update | Updates an existing session in Livestorm. |

### Session Person

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Register Session People](actions/bulk-register-session-people.md) | create | Registers multiple people for a session in Livestorm. |
| [Delete Session Person](actions/delete-session-person.md) | delete | Removes a person from a session in Livestorm. |
| [Get Session Person](actions/get-session-person.md) | read | Retrieves a session person from Livestorm. |
| [List Session People](actions/list-session-people.md) | read | Retrieves people for a session from Livestorm. |
| [Register Session Person](actions/register-session-person.md) | create | Registers a person for a session in Livestorm. |

### Session Question

| Action | Operation | Description |
| --- | --- | --- |
| [List Session Questions](actions/list-session-questions.md) | read | Retrieves questions for a session from Livestorm. |

### Session Recording

| Action | Operation | Description |
| --- | --- | --- |
| [List Session Recordings](actions/list-session-recordings.md) | read | Retrieves recordings for a session from Livestorm. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Livestorm. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Livestorm. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Livestorm. |

