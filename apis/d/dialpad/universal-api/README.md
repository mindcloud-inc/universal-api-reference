# <img src="https://images.mindcloud.co/apps/icons/dialpad_1773849841570.png" alt="Dialpad logo" width="28" height="28"> Dialpad: Universal API

Manage Dialpad users, calls, messages, and contact center resources

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dialpad/latest
- **Category:** Support / Contact Center
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dialpad.com
- **Vendor API docs:** https://developers.dialpad.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dialpad/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call](actions/get-call.md) | read | Retrieves detailed information for a concluded call in Dialpad. |
| [Get Call AI Recap](actions/get-call-ai-recap.md) | read | Retrieves an AI recap for a Dialpad call. |
| [Get Call Transcript](actions/get-call-transcript.md) | read | Retrieves a Dialpad AI transcript for a call. |
| [Initiate Call](actions/initiate-call.md) | create | Initiates an outbound call from a Dialpad user. |
| [List Calls](actions/list-calls.md) | read | Retrieves concluded call records from Dialpad. |
| [Transfer Call](actions/transfer-call.md) | update | Transfers a call to another recipient in Dialpad. |

### Call Center

| Action | Operation | Description |
| --- | --- | --- |
| [List Call Centers](actions/list-call-centers.md) | read |  |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel](actions/create-channel.md) | create | Creates a new channel in Dialpad. |
| [Get Channel](actions/get-channel.md) | read | Retrieves detailed channel information from Dialpad. |
| [List Channels](actions/list-channels.md) | read | Retrieves company channel records from Dialpad. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Dialpad. |
| [Create or Update Contact](actions/create-or-update-contact.md) | create | Creates or updates a contact in Dialpad by unique ID. |
| [Get Contact](actions/get-contact.md) | read | Retrieves detailed contact information from Dialpad. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves shared or local contacts from Dialpad. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Dialpad. |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [List Departments](actions/list-departments.md) | read |  |

### Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [Create Meeting](actions/create-meeting.md) | create | Creates a new meeting in Dialpad. |
| [Get Meeting](actions/get-meeting.md) | read | Retrieves detailed meeting information from Dialpad. |
| [List Meetings](actions/list-meetings.md) | read | Retrieves meetings for a specific Dialpad user. |

### Office

| Action | Operation | Description |
| --- | --- | --- |
| [Get Office](actions/get-office.md) | read | Retrieves detailed office information from Dialpad. |
| [List Offices](actions/list-offices.md) | read | Retrieves accessible office records from Dialpad. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Numbers](actions/list-numbers.md) | read | Retrieves company phone numbers from Dialpad. |

### Sms

| Action | Operation | Description |
| --- | --- | --- |
| [Send SMS](actions/send-sms.md) | create | Sends an SMS message from Dialpad. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Dialpad. |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Dialpad. |
| [Get User](actions/get-user.md) | read | Retrieves detailed user information from Dialpad. |
| [List Channel Members](actions/list-channel-members.md) | read | Retrieves members of a Dialpad channel. |
| [List Users](actions/list-users.md) | read | Retrieves company user records from Dialpad. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Dialpad. |
| [Update User Status](actions/update-user-status.md) | update | Updates a user's status in Dialpad. |

