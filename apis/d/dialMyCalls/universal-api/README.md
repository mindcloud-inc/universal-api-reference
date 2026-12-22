# <img src="https://images.mindcloud.co/apps/icons/dial-my-calls_1774541376600.png" alt="DialMyCalls logo" width="28" height="28"> DialMyCalls: Universal API

Send mass texts and calls, manage contacts, and track broadcasts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dialMyCalls/latest
- **Category:** Support / Contact Center
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dialmycalls.com
- **Vendor API docs:** https://www.dialmycalls.com/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dialMyCalls/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves your account details from DialMyCalls. |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Call](actions/cancel-call.md) | delete | Cancels an existing call in DialMyCalls. |
| [Create Call](actions/create-call.md) | create | Creates a new call in DialMyCalls. |
| [Get Call](actions/get-call.md) | read | Retrieves a call from DialMyCalls. |
| [List Calls](actions/list-calls.md) | read | Retrieves a list of calls from DialMyCalls. |

### Caller Id

| Action | Operation | Description |
| --- | --- | --- |
| [Add Caller ID](actions/add-caller-id.md) | create | Creates a new caller ID in DialMyCalls. |
| [Get Caller ID](actions/get-caller-id.md) | read | Retrieves a caller ID from DialMyCalls. |
| [List Caller IDs](actions/list-caller-ids.md) | read | Retrieves a list of caller IDs from DialMyCalls. |
| [Update Caller ID](actions/update-caller-id.md) | update | Updates an existing caller ID in DialMyCalls. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact](actions/add-contact.md) | create | Creates a new contact in DialMyCalls. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from DialMyCalls. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact record from DialMyCalls. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from DialMyCalls. |
| [List Contacts in Group](actions/list-contacts-in-group.md) | read | Retrieves contacts from a specific DialMyCalls group. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in DialMyCalls. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add Group](actions/add-group.md) | create | Creates a new group in DialMyCalls. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from DialMyCalls. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from DialMyCalls. |
| [List Groups](actions/list-groups.md) | read | Retrieves a list of groups from DialMyCalls. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in DialMyCalls. |

### Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [List Keywords](actions/list-keywords.md) | read | Retrieves a list of keywords from DialMyCalls. |

### Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recording (Text-to-Speech)](actions/create-recording-text-to-speech.md) | create | Creates a text-to-speech recording in DialMyCalls. |
| [Get Recording](actions/get-recording.md) | read | Retrieves a recording from DialMyCalls. |
| [List Recordings](actions/list-recordings.md) | read | Retrieves a list of recordings from DialMyCalls. |

### Text

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Text](actions/cancel-text.md) | delete | Cancels an existing text in DialMyCalls. |
| [Create Text](actions/create-text.md) | create | Creates a new text in DialMyCalls. |
| [Get Text](actions/get-text.md) | read | Retrieves a text from DialMyCalls. |
| [List Texts](actions/list-texts.md) | read | Retrieves a list of texts from DialMyCalls. |

### Vanity Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Vanity Numbers](actions/list-vanity-numbers.md) | read | Retrieves available vanity numbers from DialMyCalls. |

