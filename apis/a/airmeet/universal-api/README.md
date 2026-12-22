# <img src="https://images.mindcloud.co/apps/icons/image-2841_1777479669072.png" alt="Airmeet logo" width="28" height="28"> Airmeet: Universal API

Create, manage, and analyze Airmeet events and registrations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/airmeet/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.airmeet.com
- **Vendor API docs:** https://help.airmeet.com/support/solutions/articles/82000467794-airmeet-public-api-introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Airmeets](actions/list-airmeets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airmeet/actions/list-airmeets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Obtain Access Token](actions/obtain-access-token.md) | create | Creates a new access token in Airmeet. |

### Attendance Records

| Action | Operation | Description |
| --- | --- | --- |
| [List Booth Attendees](actions/list-booth-attendees.md) | read | Finds booth attendance records in Airmeet. |
| [List Event Replay Attendees](actions/list-event-replay-attendees.md) | read | Finds event replay attendees in Airmeet. |

### Attendees

| Action | Operation | Description |
| --- | --- | --- |
| [Add Authorized Attendee](actions/add-authorized-attendee.md) | create | Creates an authorized attendee in Airmeet. |
| [Block Attendee](actions/block-attendee.md) | update | Blocks attendee access in a specific Airmeet. |
| [List Event Attendees](actions/list-event-attendees.md) | read | Finds event attendance records in Airmeet. |
| [List Participants](actions/list-participants.md) | read | Finds participants in a specific Airmeet event. |
| [List Session Attendees](actions/list-session-attendees.md) | read | Finds session attendance records in Airmeet. |
| [Unblock Attendee](actions/unblock-attendee.md) | update | Restores attendee access in a specific Airmeet. |

### Attribution Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Registration UTMs](actions/list-registration-ut-ms.md) | read | Finds registration UTM data in Airmeet. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Registration Fields](actions/list-custom-registration-fields.md) | read | Finds custom registration fields in an Airmeet. |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booth](actions/create-booth.md) | create | Creates a new booth in Airmeet. |
| [List Booths](actions/list-booths.md) | read | Finds booths in a specific Airmeet event. |
| [List Event Tracks](actions/list-event-tracks.md) | read | Finds event tracks in a specific Airmeet. |
| [List Poll Responses](actions/list-poll-responses.md) | read | Finds poll responses in a specific Airmeet. |
| [List Questions Asked](actions/list-questions-asked.md) | read | Finds questions asked in a specific Airmeet. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Airmeet](actions/create-airmeet.md) | create | Creates a new event in Airmeet. |
| [Duplicate Event](actions/duplicate-event.md) | create | Creates a duplicate event in Airmeet. |
| [List Airmeets](actions/list-airmeets.md) | read | Finds Airmeet events accessible to your token. |
| [List Events in Series](actions/list-events-in-series.md) | read | Finds events in an Airmeet event series. |
| [Update Airmeet Status](actions/update-airmeet-status.md) | update | Updates the status of an Airmeet event. |

### Landing Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Customize Event Landing Page](actions/customize-event-landing-page.md) | update | Updates an event landing page in Airmeet. |

### Programs

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Series](actions/list-event-series.md) | read | Finds event series in an Airmeet community. |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [List Session Recordings](actions/list-session-recordings.md) | read | Finds session recording links in Airmeet. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create | Creates a new session in Airmeet. |
| [Delete Session](actions/delete-session.md) | delete | Deletes an existing session from Airmeet. |
| [List Sessions](actions/list-sessions.md) | read | Finds sessions in a specific Airmeet event. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Add Speaker](actions/add-speaker.md) | create | Creates a new speaker in Airmeet. |

