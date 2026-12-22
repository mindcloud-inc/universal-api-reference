# <img src="https://images.mindcloud.co/apps/icons/deftform-icon_1778175804318.png" alt="Deftform logo" width="28" height="28"> Deftform: Universal API

Build forms, collect responses, manage form fields, generate submission PDFs, and update supported form settings through the Deftform API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/deftform/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://deftform.com/
- **Vendor API docs:** https://help.deftform.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Forms](actions/list-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deftform/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms](actions/list-forms.md) | read | Retrieves forms and fields from Deftform. |
| [Update Form Settings](actions/update-form-settings.md) | update | Updates existing form settings in Deftform. |

### Form Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Fields](actions/list-form-fields.md) | read | Retrieves fields for a form from Deftform. |

### Form Response

| Action | Operation | Description |
| --- | --- | --- |
| [Add Form Response](actions/add-form-response.md) | create | Creates a form response in Deftform. |
| [List Form Responses](actions/list-form-responses.md) | read | Retrieves responses for a form from Deftform. |

### Submission Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Get Submission PDF](actions/get-submission-pdf.md) | read | Retrieves a submission PDF link from Deftform. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves your workspace details from Deftform. |

