# <img src="https://images.mindcloud.co/apps/icons/favicon-intercom-help-48x48_1776087364279.png" alt="PromptHub logo" width="28" height="28"> PromptHub: Universal API

Manage PromptHub projects, retrieve prompts, and run prompt revisions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/promptHub/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.prompthub.us
- **Vendor API docs:** https://intercom.help/prompthub/en/articles/8541389-prompthub-api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/promptHub/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves projects for a PromptHub team. |

### Project Head

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Head](actions/get-project-head.md) | read | Retrieves a PromptHub project's head revision. |

### Project Run

| Action | Operation | Description |
| --- | --- | --- |
| [Run Project](actions/run-project.md) | create | Runs a PromptHub project by project ID. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated user from PromptHub. |

