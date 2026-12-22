# <img src="https://images.mindcloud.co/apps/icons/avoma_1773843227254.png" alt="Avoma logo" width="28" height="28"> Avoma: Universal API

Manage Avoma meetings, notes, recordings, and conversation insights

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/avoma/latest
- **Category:** Communication / Video Communications
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.avoma.com
- **Vendor API docs:** https://dev.avoma.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avoma/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Create Call](actions/create-call.md) | create | Creates a new call in Avoma. |
| [Get Call](actions/get-call.md) | read | Retrieves a call by external ID from Avoma. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from Avoma. |
| [Update Call](actions/update-call.md) | update | Updates an existing call in Avoma. |

### Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Meeting](actions/get-meeting.md) | read | Retrieves a meeting from Avoma. |
| [List Meetings](actions/list-meetings.md) | read | Retrieves meetings from Avoma. |

### Meetinginsight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Meeting Insights](actions/get-meeting-insights.md) | read | Retrieves insights for a completed meeting from Avoma. |

### Meetingoutcome

| Action | Operation | Description |
| --- | --- | --- |
| [Create Meeting Outcome](actions/create-meeting-outcome.md) | create | Creates a new meeting outcome in Avoma. |
| [Delete Meeting Outcome](actions/delete-meeting-outcome.md) | delete | Deletes an existing meeting outcome from Avoma. |
| [Get Meeting Outcome](actions/get-meeting-outcome.md) | read | Retrieves a meeting outcome from Avoma. |
| [List Meeting Outcomes](actions/list-meeting-outcomes.md) | read | Retrieves meeting outcomes from Avoma. |
| [Update Meeting Outcome](actions/update-meeting-outcome.md) | update | Updates an existing meeting outcome in Avoma. |

### Meetingsegment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Meeting Segments](actions/get-meeting-segments.md) | read | Retrieves segments for a meeting from Avoma. |

### Meetingsentiment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Meeting Sentiments](actions/get-meeting-sentiments.md) | read | Retrieves sentiments for a meeting from Avoma. |

### Meetingtype

| Action | Operation | Description |
| --- | --- | --- |
| [Create Meeting Type](actions/create-meeting-type.md) | create | Creates a new meeting type in Avoma. |
| [Delete Meeting Type](actions/delete-meeting-type.md) | delete | Deletes an existing meeting type from Avoma. |
| [Get Meeting Type](actions/get-meeting-type.md) | read | Retrieves a meeting type from Avoma. |
| [List Meeting Types](actions/list-meeting-types.md) | read | Retrieves meeting types from Avoma. |
| [Update Meeting Type](actions/update-meeting-type.md) | update | Updates an existing meeting type in Avoma. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from Avoma. |

### Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recording](actions/get-recording.md) | read | Retrieves a recording for a meeting from Avoma. |
| [Get Recording By UUID](actions/get-recording-by-uuid.md) | read | Retrieves a recording by UUID from Avoma. |

### Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transcription](actions/get-transcription.md) | read | Retrieves a transcription from Avoma. |
| [List Transcriptions](actions/list-transcriptions.md) | read | Retrieves transcriptions from Avoma. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Avoma. |

