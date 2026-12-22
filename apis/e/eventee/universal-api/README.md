# <img src="https://images.mindcloud.co/apps/icons/eventee_1775839593918.png" alt="Eventee logo" width="28" height="28"> Eventee: Universal API

Manage Eventee event content, attendees, registrations, reviews, halls, lectures, partners, pauses, speakers, and tracks through the Eventee Public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eventee/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://eventee.com
- **Vendor API docs:** https://publiceventeeapi.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Event Content](actions/get-event-content.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventee/actions/get-event-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Attendees

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Attendee](actions/delete-attendee.md) | delete | Deletes an attendee from Eventee. |
| [Invite Attendees](actions/invite-attendees.md) | create | Creates attendee invitations in Eventee. |
| [List Participants](actions/list-participants.md) | read | Retrieves participants from Eventee. |
| [Update Attendee Check-In](actions/update-attendee-check-in.md) | update | Updates attendee check-in status in Eventee. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Partner](actions/create-partner.md) | create | Creates a partner in Eventee. |
| [Delete Partner](actions/delete-partner.md) | delete | Deletes an existing partner from Eventee. |
| [List Partners](actions/list-partners.md) | read | Retrieves partners from Eventee. |
| [Update Partner](actions/update-partner.md) | update | Updates an existing partner in Eventee. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Speaker](actions/create-speaker.md) | create | Creates a speaker in Eventee. |
| [Delete Speaker](actions/delete-speaker.md) | delete | Deletes an existing speaker from Eventee. |
| [Update Speaker](actions/update-speaker.md) | update | Updates an existing speaker in Eventee. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Content](actions/get-event-content.md) | read | Retrieves event content from Eventee. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Eventee. |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Registration](actions/delete-registration.md) | delete | Deletes a registration from Eventee. |
| [Invite Registrations](actions/invite-registrations.md) | create | Creates registration invitations in Eventee. |
| [List Registrations](actions/list-registrations.md) | read | Retrieves registrations from Eventee. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Track](actions/create-track.md) | create | Creates a track in Eventee. |
| [Delete Track](actions/delete-track.md) | delete | Deletes an existing track from Eventee. |
| [Update Track](actions/update-track.md) | update | Updates an existing track in Eventee. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Hall](actions/create-hall.md) | create | Creates a hall in Eventee. |
| [Delete Hall](actions/delete-hall.md) | delete | Deletes an existing hall from Eventee. |
| [Update Hall](actions/update-hall.md) | update | Updates an existing hall in Eventee. |

### Satisfaction Responses

| Action | Operation | Description |
| --- | --- | --- |
| [List Reviews](actions/list-reviews.md) | read | Retrieves reviews from Eventee. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lecture](actions/create-lecture.md) | create | Creates a lecture in Eventee. |
| [Create Pause](actions/create-pause.md) | create | Creates a pause in Eventee. |
| [Delete Lecture](actions/delete-lecture.md) | delete | Deletes an existing lecture from Eventee. |
| [Delete Pause](actions/delete-pause.md) | delete | Deletes an existing pause from Eventee. |
| [Update Lecture](actions/update-lecture.md) | update | Updates an existing lecture in Eventee. |
| [Update Pause](actions/update-pause.md) | update | Updates an existing pause in Eventee. |

