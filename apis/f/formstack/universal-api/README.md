# <img src="https://images.mindcloud.co/apps/icons/formstack_1773180056232.png" alt="Formstack logo" width="28" height="28"> Formstack: Universal API

Build forms, collect submissions, and automate workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/formstack/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.formstack.com
- **Vendor API docs:** https://developers.formstack.com/reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formstack/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form Field](actions/create-form-field.md) | create | Creates a new field in a Formstack form. |
| [Delete Form Field](actions/delete-form-field.md) | delete | Permanently deletes a field from a Formstack form. |
| [Get Form Field](actions/get-form-field.md) | read | Retrieves a field from a Formstack form. |
| [List Form Fields](actions/list-form-fields.md) | read | Retrieves fields for a form from Formstack. |
| [Update Form Field](actions/update-form-field.md) | update | Updates an existing field in a Formstack form. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Formstack. |
| [Get Folder](actions/get-folder.md) | read | Retrieves details for a folder from Formstack. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders and subfolders from Formstack. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Form](actions/copy-form.md) | create | Creates a copy of a form in Formstack. |
| [Create Form](actions/create-form.md) | create | Creates a new form in Formstack. |
| [Create Form Prefill URL](actions/create-form-prefill-url.md) | create | Generates a prefilled form URL in Formstack. |
| [Delete Form](actions/delete-form.md) | delete | Deletes a form from Formstack by marking it as deleted. |
| [Get Form](actions/get-form.md) | read | Retrieves details for a form from Formstack. |
| [Get Form HTML](actions/get-form-html.md) | read | Retrieves HTML markup for a form from Formstack. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from Formstack with filtering and sorting. |
| [Update Form](actions/update-form.md) | update | Updates an existing form in Formstack. |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Create Submission](actions/create-submission.md) | create | Creates a new submission in Formstack. |
| [Delete Submission](actions/delete-submission.md) | delete | Permanently deletes a submission and its associated data from Formstack. |
| [Get Submission](actions/get-submission.md) | read | Retrieves details for a submission from Formstack. |
| [List Form Submissions](actions/list-form-submissions.md) | read | Retrieves submissions for a form from Formstack. |
| [List Submissions](actions/list-submissions.md) | read | Retrieves submissions across all forms from Formstack. |
| [Update Submission](actions/update-submission.md) | update | Updates an existing submission in Formstack. |

### Submission Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Form Submissions](actions/count-form-submissions.md) | read | Retrieves submission counts for a form from Formstack. |

### Submission Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Get Submission Upload](actions/get-submission-upload.md) | read | Retrieves an uploaded file from a Formstack submission. |

