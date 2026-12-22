# <img src="https://images.mindcloud.co/apps/icons/pickfu-icon-filled-256_1774973670513.png" alt="PickFu logo" width="28" height="28"> PickFu: Universal API

Build and manage PickFu surveys, audience targeting traits, projects, tags, playbooks, and survey responses from MindCloud.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pickFu/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pickfu.com
- **Vendor API docs:** https://www.pickfu.com/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Surveys](actions/list-surveys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/list-surveys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (16)

### Audiences

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reporting Traits](actions/get-reporting-traits.md) | read |  |
| [Get Targeting Traits](actions/get-targeting-traits.md) | read |  |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Survey](actions/create-survey.md) | create |  |
| [Delete Survey](actions/delete-survey.md) | delete |  |
| [Get Survey](actions/get-survey.md) | read |  |
| [Get Survey Responses](actions/get-survey-responses.md) | read |  |
| [List Surveys](actions/list-surveys.md) | read |  |
| [Update Survey](actions/update-survey.md) | update |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Update Project](actions/update-project.md) | update |  |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create |  |
| [List Tags](actions/list-tags.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Playbooks](actions/list-playbooks.md) | read |  |
| [Search Help Articles](actions/search-help-articles.md) | read |  |

