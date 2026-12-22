# TalentHR Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model TalentHR expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentHR/actions/get-directory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## TalentHR actions that support pagination

- [Get Directory](actions/get-directory.md)
- [List Candidates](actions/list-candidates.md)
- [List Employee Assets](actions/list-employee-assets.md)
- [List Employee Completed Tasks](actions/list-employee-completed-tasks.md)
- [List Employee Pending Tasks](actions/list-employee-pending-tasks.md)
- [List Employee Time Off Requests](actions/list-employee-time-off-requests.md)
- [List Job Position Applicants](actions/list-job-position-applicants.md)
