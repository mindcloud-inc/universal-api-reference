# <img src="https://images.mindcloud.co/apps/icons/digital-samba_1776700208206.png" alt="Digital Samba logo" width="28" height="28"> Digital Samba: Universal API

Digital Samba Embedded provides video conferencing rooms, sessions, participants, recordings, roles, libraries, live usage, statistics, and webhooks through REST APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/digitalSamba/latest
- **Category:** Communication / Video Communications
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.digitalsamba.com
- **Vendor API docs:** https://docs.digitalsamba.com/reference/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get all team rooms](actions/get-all-team-rooms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitalSamba/actions/get-all-team-rooms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Default Room Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get default room settings](actions/get-default-room-settings.md) | read | Retrieves default room settings from Digital Samba. |
| [Update default room settings](actions/update-default-room-settings.md) | update | Updates default room settings in Digital Samba. |

### Libraries

| Action | Operation | Description |
| --- | --- | --- |
| [Get available libraries for the team](actions/get-available-libraries-for-the-team.md) | read | Retrieves team libraries from Digital Samba. |
| [Get available library files](actions/get-available-library-files.md) | read | Retrieves library files from Digital Samba. |
| [Get the specified library hierarchy](actions/get-the-specified-library-hierarchy.md) | read | Retrieves a library hierarchy from Digital Samba. |

### Live

| Action | Operation | Description |
| --- | --- | --- |
| [Get rooms with live participants count](actions/get-rooms-with-live-participants-count.md) | read | Retrieves live participant counts for rooms in Digital Samba. |
| [Get rooms with live participants data](actions/get-rooms-with-live-participants-data.md) | read | Retrieves live participant data for rooms in Digital Samba. |

### Participants

| Action | Operation | Description |
| --- | --- | --- |
| [Get all participants](actions/get-all-participants.md) | read | Retrieves participants from Digital Samba. |
| [Get all room participants](actions/get-all-room-participants.md) | read | Retrieves room participants from Digital Samba. |
| [Get all session participants](actions/get-all-session-participants.md) | read | Retrieves session participants from Digital Samba. |
| [Get participant statistics](actions/get-participant-statistics.md) | read | Retrieves participant statistics from Digital Samba. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [Get available permissions for roles](actions/get-available-permissions-for-roles.md) | read | Retrieves role permissions from Digital Samba. |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [Archive recording](actions/archive-recording.md) | update | Updates a recording to archived in Digital Samba. |
| [Download the specified recording](actions/download-the-specified-recording.md) | read | Retrieves a recording download from Digital Samba. |
| [Get all team recordings](actions/get-all-team-recordings.md) | read | Retrieves team recordings from Digital Samba. |
| [Get archived team recordings](actions/get-archived-team-recordings.md) | read | Retrieves archived team recordings from Digital Samba. |
| [Get bookmarks](actions/get-bookmarks.md) | read | Retrieves recording bookmarks from Digital Samba. |
| [Get the specified recording](actions/get-the-specified-recording.md) | read | Retrieves a recording from Digital Samba. |
| [Unarchive recording](actions/unarchive-recording.md) | update | Updates a recording to unarchived in Digital Samba. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new role](actions/create-a-new-role.md) | create | Creates a new role in Digital Samba. |
| [Get available roles for the team](actions/get-available-roles-for-the-team.md) | read | Retrieves team roles from Digital Samba. |
| [Get the specified role](actions/get-the-specified-role.md) | read | Retrieves a role from Digital Samba. |
| [Update the specified role](actions/update-the-specified-role.md) | update | Updates an existing role in Digital Samba. |

### Rooms

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new room](actions/create-a-new-room.md) | create | Creates a new room in Digital Samba. |
| [Create a question in the room](actions/create-a-question-in-the-room.md) | create | Creates a room question in Digital Samba. |
| [Create room token](actions/create-room-token.md) | create | Creates a room access token in Digital Samba. |
| [Delete room](actions/delete-room.md) | delete | Deletes an existing room from Digital Samba. |
| [Get all team rooms](actions/get-all-team-rooms.md) | read | Retrieves team rooms from Digital Samba. |
| [Get chat messages](actions/get-chat-messages.md) | read | Retrieves room chat messages from Digital Samba. |
| [Get questions and answers](actions/get-questions-and-answers.md) | read | Retrieves room questions and answers from Digital Samba. |
| [Get room transcripts](actions/get-room-transcripts.md) | read | Retrieves room transcripts from Digital Samba. |
| [Get the specified room](actions/get-the-specified-room.md) | read | Retrieves a room from Digital Samba. |
| [Send chat message](actions/send-chat-message.md) | create | Creates a room chat message in Digital Samba. |
| [Update room](actions/update-room.md) | update | Updates an existing room in Digital Samba. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Get all room sessions](actions/get-all-room-sessions.md) | read | Retrieves room sessions from Digital Samba. |
| [Get all sessions](actions/get-all-sessions.md) | read | Retrieves sessions from Digital Samba. |
| [Get session statistics](actions/get-session-statistics.md) | read | Retrieves session statistics from Digital Samba. |
| [Get session summary](actions/get-session-summary.md) | read | Retrieves a session summary from Digital Samba. |
| [Get session transcripts](actions/get-session-transcripts.md) | read | Retrieves session transcripts from Digital Samba. |

### Webhooks

| Action | Operation | Description |
| --- | --- | --- |
| [Get webhooks for the team](actions/get-webhooks-for-the-team.md) | read | Retrieves team webhooks from Digital Samba. |

