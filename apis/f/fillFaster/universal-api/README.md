# <img src="https://images.mindcloud.co/apps/icons/fillfaster-icon_1776183932162.png" alt="FillFaster logo" width="28" height="28"> FillFaster: Universal API

FillFaster API integration for forms, submissions, PDFs, and webhook management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fillFaster/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fillfaster.com
- **Vendor API docs:** https://documenter.getpostman.com/view/18912453/2s8ZDVZ3UJ

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fillFaster/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Generate PDF](actions/generate-pdf.md) | create | Generates a filled PDF from a FillFaster form. |
| [Get Submission PDF](actions/get-submission-pdf.md) | read | Retrieves a submission PDF from FillFaster by submission ID. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms](actions/list-forms.md) | read | Retrieves a list of active forms from FillFaster. |
| [Update Form Settings](actions/update-form-settings.md) | update | Updates settings for an existing form in FillFaster. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bulk Submissions](actions/create-bulk-submissions.md) | create | Creates multiple submissions in FillFaster. |
| [Create Submission Link](actions/create-submission-link.md) | create | Creates a unique submission link in FillFaster. |
| [Get Form Fields](actions/get-form-fields.md) | read | Retrieves form fields from FillFaster by form ID. |
| [Get Form Settings](actions/get-form-settings.md) | read | Retrieves form settings from FillFaster by form ID. |
| [Get Submission Status](actions/get-submission-status.md) | read | Retrieves submission status from FillFaster by submission ID. |
| [Get Submissions List](actions/get-submissions-list.md) | read | Retrieves submissions for a specific FillFaster form. |
| [Subscribe Webhook](actions/subscribe-webhook.md) | create | Subscribes a webhook URL to a FillFaster form. |
| [Unsubscribe Webhook](actions/unsubscribe-webhook.md) | delete | Removes a webhook URL from a FillFaster form. |
| [Update Submission](actions/update-submission.md) | update | Updates an existing submission in FillFaster. |

