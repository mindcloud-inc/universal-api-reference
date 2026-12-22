# <img src="https://images.mindcloud.co/apps/icons/dataforms-icon-square_1775487104777.png" alt="DataForms.io logo" width="28" height="28"> DataForms.io: Universal API

Access DataForms.io templates, fields, forms, entries, and current-user data through the official REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dataFormsio/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dataforms.io
- **Vendor API docs:** https://dataforms.readme.io/reference/getting-started-with-your-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataFormsio/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Data Form](actions/create-data-form.md) | create | Creates a new data form in DataForms.io. |
| [Delete Data Form](actions/delete-data-form.md) | delete | Deletes an existing data form from DataForms.io. |
| [Get Data Form](actions/get-data-form.md) | read | Retrieves a data form from DataForms.io. |
| [List Data Forms](actions/list-data-forms.md) | read | Retrieves data forms from DataForms.io. |
| [Update Data Form](actions/update-data-form.md) | update | Updates an existing data form in DataForms.io. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template from DataForms.io. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from DataForms.io. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in DataForms.io. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entry](actions/get-entry.md) | read | Retrieves an entry from DataForms.io. |
| [Get Field](actions/get-field.md) | read | Retrieves a field from DataForms.io. |
| [List Entries](actions/list-entries.md) | read | Retrieves entries from DataForms.io. |
| [List Fields](actions/list-fields.md) | read | Retrieves fields from DataForms.io. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from DataForms.io. |

