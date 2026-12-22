# <img src="https://images.mindcloud.co/apps/icons/plato-forms_1775237021350.png" alt="PlatoForms logo" width="28" height="28"> PlatoForms: Universal API

Convert PDFs and build forms, submissions, and workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/platoForms/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.platoforms.com/
- **Vendor API docs:** https://apidocs.platoforms.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/platoForms/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a new form in PlatoForms. |
| [Create Form Invitation](actions/create-form-invitation.md) | create | Creates a new form invitation in PlatoForms. |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in PlatoForms. |
| [Delete Form Invitation](actions/delete-form-invitation.md) | delete | Deletes an existing form invitation from PlatoForms. |
| [Delete Submission](actions/delete-submission.md) | delete | Deletes an existing submission from PlatoForms. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from PlatoForms. |
| [Get Draft Submission Detail](actions/get-draft-submission-detail.md) | read | Retrieves draft submission details from PlatoForms. |
| [Get Form Fields Definition](actions/get-form-fields-definition.md) | read | Retrieves form field definitions from PlatoForms. |
| [Get Form Invitation](actions/get-form-invitation.md) | read | Retrieves form invitation details from PlatoForms. |
| [Get Form Metadata](actions/get-form-metadata.md) | read | Retrieves metadata for a form from PlatoForms. |
| [Get Submission Detail](actions/get-submission-detail.md) | read | Retrieves detailed submission data from PlatoForms. |
| [Get Submission Revision History](actions/get-submission-revision-history.md) | read | Retrieves submission revision history from PlatoForms. |
| [Get Webhook Details](actions/get-webhook-details.md) | read | Retrieves webhook subscription details from PlatoForms. |
| [Get Webhook Test Data](actions/get-webhook-test-data.md) | read | Retrieves webhook test data for a form from PlatoForms. |
| [List Form Draft Submissions](actions/list-form-draft-submissions.md) | read | Retrieves draft form submissions from PlatoForms. |
| [List Form Submissions](actions/list-form-submissions.md) | read | Retrieves form submission metadata from PlatoForms. |
| [List Form Webhooks](actions/list-form-webhooks.md) | read | Retrieves webhooks for a form from PlatoForms. |
| [List Forms](actions/list-forms.md) | read | Retrieves a list of forms from PlatoForms. |
| [Submit Form](actions/submit-form.md) | create | Creates a new form submission in PlatoForms. |
| [Update Dropdown List Options](actions/update-dropdown-list-options.md) | update | Updates dropdown list options for a form in PlatoForms. |
| [Update Form](actions/update-form.md) | update | Updates an existing form in PlatoForms. |
| [Update Form Fields](actions/update-form-fields.md) | update | Updates form field definitions in PlatoForms. |
| [Update Form Invitation](actions/update-form-invitation.md) | update | Updates an existing form invitation in PlatoForms. |
| [Update Form Submission](actions/update-form-submission.md) | update | Updates an existing form submission in PlatoForms. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Complete Workflow Chain](actions/get-complete-workflow-chain.md) | read | Retrieves a complete workflow chain from PlatoForms. |
| [List Team Workflows](actions/list-team-workflows.md) | read | Retrieves team workflow details from PlatoForms. |
| [List Workflow Execution Trees](actions/list-workflow-execution-trees.md) | read | Retrieves workflow execution trees from PlatoForms. |
| [List Workflow First-Step Submissions](actions/list-workflow-first-step-submissions.md) | read | Retrieves first-step workflow submissions from PlatoForms. |
| [Submit Workflow Step](actions/submit-workflow-step.md) | create | Creates a workflow step submission in PlatoForms. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get API User Information](actions/get-api-user-information.md) | read | Retrieves the current API user's details from PlatoForms. |

