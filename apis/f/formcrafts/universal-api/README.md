# <img src="https://images.mindcloud.co/apps/icons/formcrafts_1773928503627.png" alt="Formcrafts logo" width="28" height="28"> Formcrafts: Universal API

Manage forms, responses, files, and workspaces in Formcrafts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/formcrafts/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://formcrafts.com
- **Vendor API docs:** https://formcrafts.com/help/developers/api-docs-v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formcrafts/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Content](actions/get-file-content.md) | read | Retrieves the content of an uploaded file from Formcrafts. |
| [List Files](actions/list-files.md) | read | Retrieves a list of uploaded files from Formcrafts. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read | Retrieves a specific form from Formcrafts. |
| [List Forms](actions/list-forms.md) | read | Retrieves a list of forms from Formcrafts. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Responses](actions/list-form-responses.md) | read | Retrieves responses for a form from Formcrafts. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves a list of workspaces from Formcrafts. |

