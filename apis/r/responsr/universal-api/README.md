# <img src="https://images.mindcloud.co/apps/icons/cropped-favicon-450x450-2_1775063510605.png" alt="Responsr logo" width="28" height="28"> Responsr: Universal API

Responsr is a customer and employee feedback platform for surveys, projects, respondents, analytics, and operational follow-up.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/responsr/latest
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://responsr.io
- **Vendor API docs:** https://app.responsr.io/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/responsr/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access Token](actions/get-access-token.md) | read |  |
| [Get Default Access Token](actions/get-default-access-token.md) | read |  |
| [List Access Tokens](actions/list-access-tokens.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Person](actions/get-default-person.md) | read |  |
| [Get Person](actions/get-person.md) | read |  |
| [List Persons](actions/list-persons.md) | read |  |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Project Variable](actions/get-default-project-variable.md) | read |  |
| [Get Project Variable](actions/get-project-variable.md) | read |  |
| [List Project Variables](actions/list-project-variables.md) | read |  |
| [List Variables](actions/list-variables.md) | read |  |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Project Survey](actions/get-default-project-survey.md) | read |  |
| [Get Project Survey](actions/get-project-survey.md) | read |  |
| [List Project Surveys](actions/list-project-surveys.md) | read |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default User Group](actions/get-default-user-group.md) | read |  |
| [Get User Group](actions/get-user-group.md) | read |  |
| [List User Groups](actions/list-user-groups.md) | read |  |

### Issues

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Case](actions/get-project-case.md) | read |  |
| [List Project Cases](actions/list-project-cases.md) | read |  |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Notification](actions/get-project-notification.md) | read |  |
| [List Notifications](actions/list-notifications.md) | read |  |
| [List Project Notifications](actions/list-project-notifications.md) | read |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Project](actions/get-default-project.md) | read |  |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Dashboard](actions/get-project-dashboard.md) | read |  |
| [Get Project Result](actions/get-project-result.md) | read |  |
| [List Project Dashboards](actions/list-project-dashboards.md) | read |  |
| [List Project Results](actions/list-project-results.md) | read |  |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Language](actions/get-default-language.md) | read |  |
| [Get Language](actions/get-language.md) | read |  |
| [List Languages](actions/list-languages.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default User](actions/get-default-user.md) | read |  |
| [Get User](actions/get-user.md) | read |  |
| [List Project Users](actions/list-project-users.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Project Webhook](actions/get-default-project-webhook.md) | read |  |
| [Get Project Webhook](actions/get-project-webhook.md) | read |  |
| [List Project Webhooks](actions/list-project-webhooks.md) | read |  |

### Webhook Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Events](actions/list-webhook-events.md) | read |  |

### Workflow Runs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Async Task](actions/get-async-task.md) | read |  |
| [List Async Tasks](actions/list-async-tasks.md) | read |  |

