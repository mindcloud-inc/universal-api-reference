# <img src="https://images.mindcloud.co/apps/icons/leadspicker-icon_1778172207416.png" alt="Leadspicker logo" width="28" height="28"> Leadspicker: Universal API

Leadspicker is a sales automation and lead generation platform for finding prospects, managing outreach projects, tracking engagement, and working with sequences, replies, accounts, and enrichment data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leadspicker/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.leadspicker.com
- **Vendor API docs:** https://app.leadspicker.com/app/sb/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User Info](actions/get-current-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadspicker/actions/get-current-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Api Changelog Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List API Changelog Entries](actions/list-api-changelog-entries.md) | read | Retrieves API changelog entries from Leadspicker. |

### Dashboard Event Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Dashboard Event Types](actions/list-dashboard-event-types.md) | read | Retrieves dashboard timeline event types from Leadspicker. |

### Dashboard Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dashboard Statistics](actions/get-dashboard-statistics.md) | read | Retrieves dashboard statistics from Leadspicker. |

### Dashboard Timeline Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Dashboard Timeline Events](actions/list-dashboard-timeline-events.md) | read | Retrieves dashboard timeline events from Leadspicker. |

### Email Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Accounts](actions/list-email-accounts.md) | read | Retrieves email accounts from Leadspicker. |

### Inbound Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Inbound Messages](actions/list-inbound-messages.md) | read | Retrieves inbound messages from Leadspicker. |

### Inbound Message Signature

| Action | Operation | Description |
| --- | --- | --- |
| [List Inbound Message Signatures](actions/list-inbound-message-signatures.md) | read | Retrieves inbound message signatures from Leadspicker. |

### Linkedin Account

| Action | Operation | Description |
| --- | --- | --- |
| [List LinkedIn Accounts](actions/list-linkedin-accounts.md) | read | Retrieves LinkedIn accounts from Leadspicker. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from Leadspicker. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person](actions/get-person.md) | read | Retrieves a person from Leadspicker. |
| [Get Person Summary](actions/get-person-summary.md) | read | Retrieves a simplified person record from Leadspicker. |
| [List Persons](actions/list-persons.md) | read | Retrieves persons from Leadspicker. |

### Person Communication

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person Communication](actions/get-person-communication.md) | read | Retrieves communication for a person in Leadspicker. |

### Person Label

| Action | Operation | Description |
| --- | --- | --- |
| [List Person Labels](actions/list-person-labels.md) | read | Retrieves person labels from Leadspicker. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Leadspicker. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Leadspicker. |

### Project Person

| Action | Operation | Description |
| --- | --- | --- |
| [List Project People](actions/list-project-people.md) | read | Retrieves people for a project in Leadspicker. |

### Project Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Statistics](actions/get-project-statistics.md) | read | Retrieves sequence statistics for a project in Leadspicker. |

### Project Timeline Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Timeline Events](actions/list-project-timeline-events.md) | read | Retrieves timeline events for a project in Leadspicker. |

### Sequence Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sequence Message](actions/get-sequence-message.md) | read | Retrieves a sequence message from Leadspicker. |
| [List Sequence Messages](actions/list-sequence-messages.md) | read | Retrieves sequence messages from Leadspicker. |

### Sequence Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Sequence Templates](actions/list-sequence-templates.md) | read | Retrieves sequence templates from Leadspicker. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Info](actions/get-current-user-info.md) | read | Retrieves current user information from Leadspicker. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Leadspicker. |

