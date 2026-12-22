# Testlify Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Testlify expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-assessment-candidates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assessmentId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Testlify actions that support pagination

- [List Assessment Candidates](actions/list-assessment-candidates.md)
- [List Assessments](actions/list-assessments.md)
- [List Candidates](actions/list-candidates.md)
- [List Questions](actions/list-questions.md)
- [List Test Libraries](actions/list-test-libraries.md)
- [List Workspace Users](actions/list-workspace-users.md)
