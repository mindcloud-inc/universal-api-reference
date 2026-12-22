# <img src="https://images.mindcloud.co/apps/icons/basin_1773670708999.png" alt="Basin logo" width="28" height="28"> Basin: Universal API

Manage Basin forms, submissions, projects, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/basin/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://usebasin.com
- **Vendor API docs:** https://usebasin.com/api_docs/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Domains](actions/list-domains.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/basin/actions/list-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Domains](actions/list-domains.md) | read | Retrieves domain records from Basin. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new form in Basin. |
| [Delete Form](actions/delete-form.md) | delete | Deletes an existing form from Basin. |
| [List Forms](actions/list-forms.md) | read | Retrieves form records from Basin. |
| [Show Form](actions/show-form.md) | read | Retrieves form details from Basin. |
| [Update Form](actions/update-form.md) | update | Updates an existing form in Basin. |

### Form View

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Views](actions/list-form-views.md) | read | Retrieves form view records from Basin. |
| [Show Form View](actions/show-form-view.md) | read | Retrieves form view details from Basin. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Basin. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Basin. |
| [List Projects](actions/list-projects.md) | read | Retrieves project records from Basin. |
| [Show Project](actions/show-project.md) | read | Retrieves project details from Basin. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Basin. |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Submission](actions/delete-submission.md) | delete | Deletes an existing submission from Basin. |
| [List Submissions](actions/list-submissions.md) | read | Retrieves submission records from Basin. |
| [Refire Submission Webhooks](actions/refire-submission-webhooks.md) | create | Re-fires webhooks for one submission in Basin. |
| [Refire Submission Webhooks Batch](actions/refire-submission-webhooks-batch.md) | create | Re-fires webhooks for multiple submissions in Basin. |
| [Show Submission](actions/show-submission.md) | read | Retrieves submission details from Basin. |
| [Update Submission](actions/update-submission.md) | update | Updates an existing submission in Basin. |

