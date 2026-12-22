# <img src="https://images.mindcloud.co/apps/icons/images-13_1774634443561.jpeg" alt="Evenium logo" width="28" height="28"> Evenium: Universal API

Evenium is an event management and guest registration platform for organizers to manage events, guests, registrations, and related event operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/evenium/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://evenium.com
- **Vendor API docs:** https://static.evenium.com/api-docs/organizer/index-json.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evenium/actions/list-events/run" \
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

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Evenium. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Evenium. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Evenium. |
| [Get Contact by Custom ID](actions/get-contact-by-custom-id.md) | read | Retrieves a contact from Evenium by custom ID. |
| [Import Contacts](actions/import-contacts.md) | update | Imports contacts into Evenium. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Evenium. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Evenium. |
| [Update Contact by Custom ID](actions/update-contact-by-custom-id.md) | update | Updates a contact in Evenium by custom ID. |

### Event Part Registrations

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Part Registrations](actions/list-event-part-registrations.md) | read | Retrieves event part registrations from Evenium. |

### Event Parts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Part](actions/get-event-part.md) | read | Retrieves an event part from Evenium. |
| [List Event Parts](actions/list-event-parts.md) | read | Retrieves event parts from Evenium. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in Evenium. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Evenium. |
| [List Contact Events](actions/list-contact-events.md) | read | Retrieves a contact's events from Evenium. |
| [List Contact Events by Custom ID](actions/list-contact-events-by-custom-id.md) | read | Retrieves a contact's events from Evenium by custom ID. |
| [List Events](actions/list-events.md) | read | Retrieves events from Evenium. |

### Guest Accommodations

| Action | Operation | Description |
| --- | --- | --- |
| [List Guest Accommodations](actions/list-guest-accommodations.md) | read | Retrieves guest accommodations from Evenium. |

### Guest Post Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Guest Post Status](actions/get-guest-post-status.md) | read | Retrieves a guest post status from Evenium. |

### Guest Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Guest Status](actions/get-guest-status.md) | read | Retrieves a guest status from Evenium. |

### Guests

| Action | Operation | Description |
| --- | --- | --- |
| [Create Guest](actions/create-guest.md) | create | Creates a new guest in Evenium. |
| [Get Guest](actions/get-guest.md) | read | Retrieves a guest from Evenium. |
| [Import Guests](actions/import-guests.md) | update | Imports guests into Evenium. |
| [List Guests](actions/list-guests.md) | read | Retrieves guests from Evenium. |
| [Update Guest](actions/update-guest.md) | update | Updates an existing guest in Evenium. |
| [Update Guest Photo](actions/update-guest-photo.md) | update | Updates a guest photo in Evenium. |
| [Update Guest Post Status](actions/update-guest-post-status.md) | update | Updates a guest post status in Evenium. |
| [Update Guest Status](actions/update-guest-status.md) | update | Updates a guest status in Evenium. |

### Hotels

| Action | Operation | Description |
| --- | --- | --- |
| [List Hotels](actions/list-hotels.md) | read | Retrieves hotels from Evenium. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Log In](actions/log-in.md) | read | Retrieves an access token from Evenium. |
| [Log Out](actions/log-out.md) | read | Logs out of Evenium. |

