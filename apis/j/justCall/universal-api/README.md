# <img src="https://images.mindcloud.co/apps/icons/just-call_1774555230128.png" alt="JustCall logo" width="28" height="28"> JustCall: Universal API

Manage calls, texts, contacts, and phone numbers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/justCall/latest
- **Category:** Support / Contact Center
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://justcall.io
- **Vendor API docs:** https://developer.justcall.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List All Users](actions/list-all-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/justCall/actions/list-all-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Download Call Recording](actions/download-call-recording.md) | read | Downloads a call recording from JustCall. |
| [Get a Call](actions/get-a-call.md) | read | Retrieves a call from JustCall. |
| [Get Call Journey](actions/get-call-journey.md) | read | Retrieves a call journey from JustCall. |
| [List All Calls](actions/list-all-calls.md) | read | Retrieves calls from JustCall. |
| [Update a Call](actions/update-a-call.md) | update | Updates an existing call in JustCall. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Add Contacts to Blacklist](actions/bulk-add-contacts-to-blacklist.md) | create | Adds contacts to the JustCall blacklist. |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in JustCall. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from JustCall. |
| [Get a Contact](actions/get-a-contact.md) | read | Retrieves a contact from JustCall. |
| [List All Contacts](actions/list-all-contacts.md) | read | Retrieves contacts from JustCall. |
| [List Blacklisted Contacts](actions/list-blacklisted-contacts.md) | read | Retrieves blacklisted contacts from JustCall. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in JustCall. |
| [Update Contact Status](actions/update-contact-status.md) | update | Updates contact status in JustCall. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Phone Number](actions/get-a-phone-number.md) | read | Retrieves a phone number from JustCall. |
| [List All Phone Numbers](actions/list-all-phone-numbers.md) | read | Retrieves phone numbers from JustCall. |

### Text

| Action | Operation | Description |
| --- | --- | --- |
| [Check Reply](actions/check-reply.md) | read | Checks for a reply in JustCall. |
| [Get a Text](actions/get-a-text.md) | read | Retrieves a text from JustCall. |
| [List All Texts](actions/list-all-texts.md) | read | Retrieves texts from JustCall. |
| [Send SMS/MMS](actions/send-sms-mms.md) | create | Creates an SMS or MMS message in JustCall. |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Thread](actions/get-a-thread.md) | read | Retrieves a text thread from JustCall. |
| [List All Threads](actions/list-all-threads.md) | read | Retrieves text threads from JustCall. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get a User](actions/get-a-user.md) | read | Retrieves a user from JustCall. |
| [List All Users](actions/list-all-users.md) | read | Retrieves users from JustCall. |
| [Update User Availability](actions/update-user-availability.md) | update | Updates user availability in JustCall. |

