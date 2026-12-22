# <img src="https://images.mindcloud.co/apps/icons/click-meeting_1773855848294.png" alt="ClickMeeting logo" width="28" height="28"> ClickMeeting: Universal API

ClickMeeting: Create, host, and manage webinars, meetings, and recordings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clickMeeting/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://clickmeeting.com
- **Vendor API docs:** https://dev.clickmeeting.com/api-guide/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Phone Gateways](actions/list-phone-gateways.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickMeeting/actions/list-phone-gateways/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Access Tokens](actions/generate-access-tokens.md) | create | Creates access tokens for a conference in ClickMeeting. |
| [List Access Tokens](actions/list-access-tokens.md) | read | Retrieves access tokens for a conference in ClickMeeting. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Download Chat Archive](actions/download-chat-archive.md) | read | Downloads a chat archive from ClickMeeting by session ID. |
| [List Chats](actions/list-chats.md) | read | Retrieves chat archives from ClickMeeting sessions. |

### Conference

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conference](actions/create-conference.md) | create | Creates a new conference in ClickMeeting. |
| [Delete Conference](actions/delete-conference.md) | delete | Deletes a conference from ClickMeeting by room ID. |
| [Get Conference](actions/get-conference.md) | read | Retrieves a conference from ClickMeeting by room ID. |
| [List Conferences](actions/list-conferences.md) | read | Retrieves conferences from ClickMeeting by active or inactive status. |
| [Update Conference](actions/update-conference.md) | update | Updates a conference in ClickMeeting by room ID. |

### Conference Auto-login

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Conference Auto-Login URL](actions/generate-conference-auto-login-url.md) | create | Creates an auto-login URL for a conference in ClickMeeting. |

### Conference Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Send Conference Invitation](actions/send-conference-invitation.md) | create | Sends a conference invitation email from ClickMeeting. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from ClickMeeting by file ID. |
| [Download File](actions/download-file.md) | read | Downloads a file from ClickMeeting by file ID. |
| [Get File](actions/get-file.md) | read | Retrieves a file from ClickMeeting by file ID. |
| [List Conference Files](actions/list-conference-files.md) | read | Retrieves files for a conference in ClickMeeting. |
| [List Files](actions/list-files.md) | read | Retrieves file library files from ClickMeeting. |
| [Upload Conference File](actions/upload-conference-file.md) | create | Creates a conference file in ClickMeeting. |
| [Upload File](actions/upload-file.md) | create | Creates a file in the ClickMeeting file library. |

### Phone Gateway

| Action | Operation | Description |
| --- | --- | --- |
| [List Phone Gateways](actions/list-phone-gateways.md) | read | Retrieves available phone gateways from ClickMeeting. |

### Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Delete All Conference Recordings](actions/delete-all-conference-recordings.md) | delete | Deletes all conference recordings from ClickMeeting. |
| [Delete Recording](actions/delete-recording.md) | delete | Deletes a recording from ClickMeeting by recording ID. |
| [List Conference Recordings](actions/list-conference-recordings.md) | read | Retrieves recordings for a conference in ClickMeeting. |

### Registration

| Action | Operation | Description |
| --- | --- | --- |
| [List Conference Registrations](actions/list-conference-registrations.md) | read | Retrieves conference registrations from ClickMeeting by registration status. |
| [List Session Registrations](actions/list-session-registrations.md) | read | Retrieves registrations for a session in ClickMeeting. |
| [Register Conference Participant](actions/register-conference-participant.md) | create | Creates a conference participant registration in ClickMeeting. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conference Session](actions/get-conference-session.md) | read | Retrieves a conference session from ClickMeeting. |
| [List Conference Sessions](actions/list-conference-sessions.md) | read | Retrieves sessions for a conference in ClickMeeting. |

### Session Attendee

| Action | Operation | Description |
| --- | --- | --- |
| [List Session Attendees](actions/list-session-attendees.md) | read | Retrieves attendees for a session in ClickMeeting. |

### Session Report

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Session PDF Report](actions/generate-session-pdf-report.md) | read | Generates a session PDF report in ClickMeeting. |

### Time Zone

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Zones](actions/list-time-zones.md) | read | Retrieves available time zones from ClickMeeting. |

