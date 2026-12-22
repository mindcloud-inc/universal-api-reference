# <img src="https://images.mindcloud.co/apps/icons/images-9_1775853775356.jpeg" alt="Cisco Webex Meetings logo" width="28" height="28"> Cisco Webex Meetings: Universal API

Schedule, manage, and review Webex meetings and recordings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ciscoWebexMeetings/latest
- **Category:** Communication / Video Communications
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developer.webex.com/meeting/docs/getting-started
- **Vendor API docs:** https://developer.webex.com/meeting/docs/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Meetings](actions/list-meetings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ciscoWebexMeetings/actions/list-meetings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Meeting](actions/create-meeting.md) | create | Creates a new meeting in Cisco Webex Meetings. |
| [Delete a Meeting](actions/delete-meeting.md) | delete | Deletes an existing meeting from Cisco Webex Meetings. |
| [Delete a Summary](actions/delete-summary.md) | delete | Deletes an existing meeting summary from Cisco Webex Meetings. |
| [Download a Meeting Transcript](actions/download-meeting-transcript.md) | read | Retrieves a downloadable meeting transcript from Cisco Webex Meetings. |
| [Get a Meeting](actions/get-meeting.md) | read | Retrieves a meeting from Cisco Webex Meetings. |
| [List Meeting Transcripts](actions/list-meeting-transcripts.md) | read | Retrieves meeting transcripts from Cisco Webex Meetings. |
| [List Meetings](actions/list-meetings.md) | read | Retrieves meetings from Cisco Webex Meetings. |
| [Update a Meeting](actions/update-meeting.md) | update | Updates an existing meeting in Cisco Webex Meetings. |

### Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a Recording](actions/delete-recording.md) | delete | Deletes an existing recording from Cisco Webex Meetings. |
| [Get Recording Details](actions/get-recording-details.md) | read | Retrieves recording details from Cisco Webex Meetings. |
| [List Recordings](actions/list-recordings.md) | read | Retrieves recordings from Cisco Webex Meetings. |

