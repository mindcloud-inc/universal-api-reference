# <img src="https://images.mindcloud.co/apps/icons/jotform_1772465185334.png" alt="Jotform logo" width="28" height="28"> Jotform: Universal API

Build forms, collect submissions, accept payments, and manage responses.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/jotform/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.jotform.com
- **Vendor API docs:** https://api.jotform.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jotform/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Uploads](actions/list-form-uploads.md) | read | Retrieves uploaded files for a Jotform form. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create | Creates a form in Jotform. |
| [Delete Form](actions/delete-form.md) | delete | Deletes an existing form from Jotform. |
| [Get Form](actions/get-form.md) | read | Retrieves a form from Jotform. |
| [List User Forms](actions/list-user-forms.md) | read | Retrieves forms for the current Jotform user. |

### History

| Action | Operation | Description |
| --- | --- | --- |
| [List User History](actions/list-user-history.md) | read | Retrieves user history entries from Jotform. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List User Invoices](actions/list-user-invoices.md) | read | Retrieves user invoice records from Jotform. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Plan](actions/get-system-plan.md) | read | Retrieves a system plan from Jotform. |

### Property

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form Properties](actions/get-form-properties.md) | read | Retrieves properties for a Jotform form. |
| [Get Form Property](actions/get-form-property.md) | read | Retrieves a form property from Jotform. |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Form Question](actions/delete-form-question.md) | delete | Deletes an existing form question from Jotform. |
| [Get Form Question](actions/get-form-question.md) | read | Retrieves a form question from Jotform. |
| [List Form Questions](actions/list-form-questions.md) | read | Retrieves questions for a Jotform form. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Report](actions/delete-report.md) | delete | Deletes an existing report from Jotform. |
| [Get Report](actions/get-report.md) | read | Retrieves a report from Jotform. |
| [List User Reports](actions/list-user-reports.md) | read | Retrieves reports for the current Jotform user. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Login User](actions/login-user.md) | create | Creates a user session in Jotform. |
| [Logout User](actions/logout-user.md) | delete | Ends a user session in Jotform. |

### Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Setting By Key](actions/get-user-setting-by-key.md) | read | Retrieves a user setting from Jotform. |
| [Get User Settings](actions/get-user-settings.md) | read | Retrieves user settings from Jotform. |
| [Update User Settings](actions/update-user-settings.md) | create | Updates existing user settings in Jotform. |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form Submission](actions/create-form-submission.md) | create | Creates a form submission in Jotform. |
| [Delete Submission](actions/delete-submission.md) | delete | Deletes an existing submission from Jotform. |
| [Get Submission](actions/get-submission.md) | read | Retrieves a submission from Jotform. |
| [List Form Submissions](actions/list-form-submissions.md) | read | Retrieves submissions for a Jotform form. |
| [List User Submissions](actions/list-user-submissions.md) | read | Retrieves user submissions from Jotform. |

### Subuser

| Action | Operation | Description |
| --- | --- | --- |
| [List Sub-User Accounts](actions/list-sub-user-accounts.md) | read | Retrieves sub-user accounts from Jotform. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Monthly Usage](actions/get-monthly-usage.md) | read | Retrieves monthly usage details from Jotform. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves the current user from Jotform. |
| [Register User](actions/register-user.md) | create | Registers a new user in Jotform. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form Webhook](actions/create-form-webhook.md) | create | Creates a webhook for a Jotform form. |
| [Delete Form Webhook](actions/delete-form-webhook.md) | delete | Deletes an existing form webhook from Jotform. |
| [List Form Webhooks](actions/list-form-webhooks.md) | read | Retrieves webhooks for a Jotform form. |

