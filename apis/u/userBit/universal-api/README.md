# <img src="https://images.mindcloud.co/apps/icons/user-bit_1775235156546.png" alt="UserBit logo" width="28" height="28"> UserBit: Universal API

Research customer feedback, manage repository notes, browse projects, and work with surveys in UserBit.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/userBit/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://userbit.com/
- **Vendor API docs:** https://userbit.com/content/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userBit/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Note](actions/create-or-update-note.md) | update | Creates or updates a note in UserBit. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves repository projects from a UserBit workspace. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Survey Response](actions/create-survey-response.md) | create | Creates a survey response in UserBit. |
| [List Insights](actions/list-insights.md) | read | Retrieves insights from a UserBit repository project. |
| [List Survey Questions](actions/list-survey-questions.md) | read | Retrieves survey questions from a UserBit survey. |
| [List Surveys](actions/list-surveys.md) | read | Retrieves surveys from a UserBit repository project. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves accessible workspaces from the UserBit account. |

