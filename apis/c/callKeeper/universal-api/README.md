# <img src="https://images.mindcloud.co/apps/icons/medium-41e3867bd9ed7bc9cddd9531779c81ec_1781290488171.png" alt="CallKeeper logo" width="28" height="28"> CallKeeper: Universal API

AI-powered call management, contact, recording, scheduling, calendar, billing, and speaker-identification API integration for CallKeeper.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/callKeeper/latest
- **Category:** Support / Contact Center
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://callkeeper.ai
- **Vendor API docs:** https://api.callkeeper.ai/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User Info](actions/get-current-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callKeeper/actions/get-current-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (36)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Add Party To Call](actions/add-party-to-call.md) | update | Updates a call in CallKeeper by adding a party. |
| [Delete Call](actions/delete-call.md) | delete | Deletes an existing call from CallKeeper. |
| [Get Active Call](actions/get-active-call.md) | read | Retrieves the active call from CallKeeper. |
| [Get Call](actions/get-call.md) | read | Retrieves a specific call from CallKeeper. |
| [Hangup Call](actions/hangup-call.md) | update | Updates a call in CallKeeper by hanging up. |
| [Hold Call](actions/hold-call.md) | update | Updates a call in CallKeeper by placing it on hold. |
| [Initiate Call](actions/initiate-call.md) | create | Initiates a new call in CallKeeper. |
| [Initiate Record Me Call](actions/initiate-record-me-call.md) | create | Initiates a new record-me call in CallKeeper. |
| [Link Contact To Call](actions/link-contact-to-call.md) | update | Updates a call in CallKeeper by linking a contact. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from the current CallKeeper account. |
| [Mute Call](actions/mute-call.md) | update | Updates a call in CallKeeper by muting it. |
| [Resume Call](actions/resume-call.md) | update | Updates a call in CallKeeper by resuming it. |
| [Search Calls](actions/search-calls.md) | read | Finds calls in CallKeeper by search query. |
| [Transfer Call](actions/transfer-call.md) | update | Updates a call in CallKeeper by transferring it. |

### Call Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Stats](actions/get-call-stats.md) | read | Retrieves call statistics from the current CallKeeper account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in CallKeeper. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from CallKeeper. |
| [Delete Contact Avatar](actions/delete-contact-avatar.md) | delete | Deletes a contact avatar from CallKeeper. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a specific contact from CallKeeper. |
| [Get Contact By Phone](actions/get-contact-by-phone.md) | read | Finds a contact in CallKeeper by phone number. |
| [Import Contacts](actions/import-contacts.md) | create | Imports contacts into the current CallKeeper account. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from the current CallKeeper account. |
| [List Favorite Contacts](actions/list-favorite-contacts.md) | read | Retrieves favorite contacts from the current CallKeeper account. |
| [Quick Create Contact](actions/quick-create-contact.md) | create | Creates a new contact quickly in CallKeeper. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in CallKeeper by search query. |
| [Sync Google Contacts](actions/sync-google-contacts.md) | create | Syncs Google contacts into the current CallKeeper account. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in CallKeeper. |

### Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Recording](actions/delete-recording.md) | delete | Deletes an existing recording from CallKeeper. |
| [Download Recording](actions/download-recording.md) | read | Retrieves downloadable recording content from CallKeeper. |
| [Get Recording](actions/get-recording.md) | read | Retrieves a specific recording from CallKeeper. |
| [List Recordings](actions/list-recordings.md) | read | Retrieves recordings from the current CallKeeper account. |
| [Search Recordings](actions/search-recordings.md) | read | Finds recordings in CallKeeper by search query. |
| [Stream Recording](actions/stream-recording.md) | read | Retrieves a recording stream from CallKeeper. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Info](actions/get-current-user-info.md) | read | Retrieves current user information from CallKeeper. |
| [Get Profile](actions/get-profile.md) | read | Retrieves the current user profile from CallKeeper. |
| [Update Profile](actions/update-profile.md) | update | Updates the current user profile in CallKeeper. |

