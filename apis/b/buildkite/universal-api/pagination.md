# Buildkite Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Buildkite expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildkite/actions/list-all-builds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Buildkite actions that support pagination

- [List All Builds](actions/list-all-builds.md)
- [List Build Annotations](actions/list-build-annotations.md)
- [List Build Artifacts](actions/list-build-artifacts.md)
- [List Job Artifacts](actions/list-job-artifacts.md)
- [List Organization Builds](actions/list-organization-builds.md)
- [List Organization Members](actions/list-organization-members.md)
- [List Organizations](actions/list-organizations.md)
- [List Pipeline Builds](actions/list-pipeline-builds.md)
- [List Pipelines](actions/list-pipelines.md)
- [List Team Members](actions/list-team-members.md)
- [List Team Pipelines](actions/list-team-pipelines.md)
- [List Teams](actions/list-teams.md)
