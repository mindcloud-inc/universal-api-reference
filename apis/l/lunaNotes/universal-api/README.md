# <img src="https://images.mindcloud.co/apps/icons/lunanotes_1775494552798.png" alt="LunaNotes logo" width="28" height="28"> LunaNotes: Universal API

Manage LunaNotes notes, videos, summaries, flashcards, and diagrams

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lunaNotes/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lunanotes.io
- **Vendor API docs:** https://lunanotes.io/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Notes](actions/list-notes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Diagram](actions/get-diagram.md) | read | Retrieves a diagram from LunaNotes. |
| [Get Summary](actions/get-summary.md) | read | Retrieves a summary from LunaNotes. |
| [Get Transcript](actions/get-transcript.md) | read | Retrieves a transcript from LunaNotes. |
| [List Diagrams](actions/list-diagrams.md) | read | Retrieves diagrams from LunaNotes. |
| [List Summaries](actions/list-summaries.md) | read | Retrieves summaries from LunaNotes. |
| [List Transcripts](actions/list-transcripts.md) | read | Retrieves transcripts from LunaNotes. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Flashcard](actions/get-flashcard.md) | read | Retrieves a flashcard from LunaNotes. |
| [Get Flashcard Quiz](actions/get-flashcard-quiz.md) | read | Retrieves a flashcard quiz from LunaNotes. |
| [List Flashcard Quizzes](actions/list-flashcard-quizzes.md) | read | Retrieves flashcard quizzes from LunaNotes. |
| [List Flashcards](actions/list-flashcards.md) | read | Retrieves flashcards from LunaNotes. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Get Note](actions/get-note.md) | read | Retrieves a note from LunaNotes. |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from LunaNotes. |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video](actions/get-video.md) | read | Retrieves a video from LunaNotes. |
| [List Videos](actions/list-videos.md) | read | Retrieves videos from LunaNotes. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Retrieves API health status from LunaNotes. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from LunaNotes. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from LunaNotes. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Note Template](actions/get-note-template.md) | read | Retrieves a note template from LunaNotes. |
| [List Note Templates](actions/list-note-templates.md) | read | Retrieves note templates from LunaNotes. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from LunaNotes. |

