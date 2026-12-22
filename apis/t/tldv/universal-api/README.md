# <img src="https://images.mindcloud.co/apps/icons/tldv_1773171332831.png" alt="tl:dv logo" width="28" height="28"> tl:dv: Universal API

Manage meetings, transcripts, highlights, and imports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tldv/latest
- **Category:** Communication / Video Communications
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tldv.io
- **Vendor API docs:** https://doc.tldv.io/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Meetings](actions/list-meetings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tldv/actions/list-meetings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (5)

### Highlight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Highlights](actions/get-highlights.md) | read | Retrieves deprecated meeting highlights from tl:dv. |

### Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Meeting](actions/get-meeting.md) | read | Retrieves a meeting from tl:dv. |
| [Import Meeting](actions/import-meeting.md) | create | Imports a meeting into tl:dv from a URL. |
| [List Meetings](actions/list-meetings.md) | read | Retrieves meetings from tl:dv. |

### Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transcript](actions/get-transcript.md) | read | Retrieves a meeting transcript from tl:dv. |

