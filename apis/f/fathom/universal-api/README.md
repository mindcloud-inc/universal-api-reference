# <img src="https://images.mindcloud.co/apps/icons/fathom_1772559201868.png" alt="Fathom logo" width="28" height="28"> Fathom: Universal API

Record meetings, generate summaries, sync notes, and track follow-ups.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fathom/latest
- **Category:** Communication / Video Communications
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fathom.video
- **Vendor API docs:** https://developers.fathom.ai/api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Meetings](actions/list-meetings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fathom/actions/list-meetings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Fathom. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Fathom. |
| [Get Recording Summary](actions/get-recording-summary.md) | read | Retrieves a recording summary from Fathom. |
| [Get Transcript](actions/get-transcript.md) | read | Retrieves a transcript from Fathom. |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from Fathom. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from Fathom. |

### Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [List Meetings](actions/list-meetings.md) | read | Retrieves meetings from Fathom. |

