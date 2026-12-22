# <img src="https://images.mindcloud.co/apps/icons/optform_1775502949140.png" alt="Optform logo" width="28" height="28"> Optform: Universal API

Optform is a form-building and response-management platform for creating forms, managing questions, collecting responses, and administering workspaces, tenants, and contacts through the official REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/optform/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://optform.com
- **Vendor API docs:** https://optform.com/help/api/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Form Responses](actions/list-form-responses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/optform/actions/list-form-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Optform. |

### Form Question

| Action | Operation | Description |
| --- | --- | --- |
| [Add Long Text Question](actions/add-long-text-question.md) | create | Creates a new long-text question in an Optform form. |
| [Get Form Questions](actions/get-form-questions.md) | read | Retrieves questions for a specific Optform form. |
| [Remove Question](actions/remove-question.md) | delete | Deletes a question from an Optform form. |
| [Update Long Text Question](actions/update-long-text-question.md) | update | Updates an existing long-text question in an Optform form. |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Responses](actions/list-form-responses.md) | read | Retrieves form responses from Optform. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new form in Optform. |
| [Delete Form](actions/delete-form.md) | delete | Deletes an existing form from Optform. |
| [Get Form](actions/get-form.md) | read | Retrieves a form from Optform. |
| [List User Forms](actions/list-user-forms.md) | read | Retrieves forms created by a specific Optform user. |
| [List Workspace Forms](actions/list-workspace-forms.md) | read | Retrieves forms from a specific Optform workspace. |
| [Update Form](actions/update-form.md) | update | Updates an existing form in Optform. |

### Lead Score

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Scores](actions/list-lead-scores.md) | read | Retrieves lead scores from Optform. |

