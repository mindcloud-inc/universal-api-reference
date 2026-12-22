# <img src="https://images.mindcloud.co/apps/icons/supabugs-favicon-go_1775592227441.png" alt="Supabugs logo" width="28" height="28"> Supabugs: Universal API

API-first issue tracker for reporting, tracking, and resolving bugs across client and internal projects.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/supabugs/latest
- **Category:** Productivity / Project Management
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.supabugs.io/
- **Vendor API docs:** https://api.supabugs.io/api/public/v1/docs/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Project](actions/get-project.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supabugs/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue](actions/create-issue.md) | create | Creates a new issue in Supabugs. |
| [Delete Issue](actions/delete-issue.md) | delete | Deletes an existing issue from Supabugs. |
| [Get Issue](actions/get-issue.md) | read | Retrieves an issue from Supabugs by ID. |
| [List Issues](actions/list-issues.md) | read | Retrieves the latest 20 issues from Supabugs. |
| [Search Issues](actions/search-issues.md) | read | Finds issues in Supabugs by search criteria. |
| [Update Issue](actions/update-issue.md) | update | Updates an existing issue in Supabugs. |

### Issueattachment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Issue Attachment](actions/delete-issue-attachment.md) | delete | Deletes an attachment from a Supabugs issue. |
| [Upload Issue Attachment](actions/upload-issue-attachment.md) | create | Uploads a new attachment to a Supabugs issue. |

### Issuecomment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Issue Comment](actions/add-issue-comment.md) | create | Creates a new comment on a Supabugs issue. |
| [Delete Issue Comment](actions/delete-issue-comment.md) | delete | Deletes a comment from a Supabugs issue. |

### Lookupvalue

| Action | Operation | Description |
| --- | --- | --- |
| [List Lookup Values](actions/list-lookup-values.md) | read | Retrieves issue lookup values from Supabugs. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves current project details from Supabugs. |

