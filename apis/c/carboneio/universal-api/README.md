# <img src="https://images.mindcloud.co/apps/icons/carboneio_1774893636613.png" alt="Carbone.io logo" width="28" height="28"> Carbone.io: Universal API

Generate and convert documents from templates, manage template assets, and retrieve rendered outputs through the Carbone Cloud API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/carboneio/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://carbone.io
- **Vendor API docs:** https://carbone.io/documentation/developer/http-api/introduction.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/carboneio/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (11)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Document](actions/convert-document.md) | create | Creates a converted document from uploaded templates in Carbone.io. |
| [Generate Document](actions/generate-document.md) | create | Creates a document from a stored Carbone.io template. |
| [Retrieve Generated Document](actions/retrieve-generated-document.md) | read | Downloads a generated document from Carbone.io. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Status](actions/get-status.md) | read | Retrieves service status from Carbone.io. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Template](actions/delete-template.md) | delete | Deletes a template from Carbone.io. |
| [Download Template](actions/download-template.md) | read | Downloads a template from Carbone.io. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Carbone.io. |
| [Update Template](actions/update-template.md) | update | Updates a template in Carbone.io. |
| [Upload Template](actions/upload-template.md) | create | Creates a template in Carbone.io. |

### Template Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Template Categories](actions/list-template-categories.md) | read | Retrieves template categories from Carbone.io. |

### Template Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Template Tags](actions/list-template-tags.md) | read | Retrieves template tags from Carbone.io. |

