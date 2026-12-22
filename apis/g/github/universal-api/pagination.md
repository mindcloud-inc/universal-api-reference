# GitHub Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model GitHub expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/github/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## GitHub actions that support pagination

- [Get Authenticated User](actions/get-authenticated-user.md)
- [List Assignees](actions/list-assignees.md)
- [List Authenticated User Organizations](actions/list-authenticated-user-organizations.md)
- [List Authenticated User Repositories](actions/list-authenticated-user-repositories.md)
- [List Branches](actions/list-branches.md)
- [List Check Runs for Ref](actions/list-check-runs-for-ref.md)
- [List Commits](actions/list-commits.md)
- [List Pull Request Files](actions/list-pull-request-files.md)
- [List Pull Request Reviews](actions/list-pull-request-reviews.md)
- [List Pull Requests](actions/list-pull-requests.md)
- [List Releases](actions/list-releases.md)
- [List Repository Issues](actions/list-repository-issues.md)
- [List Repository Workflow Runs](actions/list-repository-workflow-runs.md)
- [List Repository Workflows](actions/list-repository-workflows.md)
- [Search Repositories](actions/search-repositories.md)
