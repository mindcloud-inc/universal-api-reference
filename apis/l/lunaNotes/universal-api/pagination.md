# LunaNotes Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model LunaNotes expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunaNotes/actions/list-diagrams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## LunaNotes actions that support pagination

- [List Diagrams](actions/list-diagrams.md)
- [List Flashcard Quizzes](actions/list-flashcard-quizzes.md)
- [List Flashcards](actions/list-flashcards.md)
- [List Note Templates](actions/list-note-templates.md)
- [List Notes](actions/list-notes.md)
- [List Summaries](actions/list-summaries.md)
- [List Tags](actions/list-tags.md)
- [List Transcripts](actions/list-transcripts.md)
- [List Videos](actions/list-videos.md)
