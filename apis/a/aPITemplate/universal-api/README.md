# <img src="https://images.mindcloud.co/apps/icons/images_1773784573320.png" alt="API Template logo" width="28" height="28"> API Template: Universal API

Generate PDFs and images, manage templates, and merge PDFs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aPITemplate/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://apitemplate.io/
- **Vendor API docs:** https://apitemplate.io/apiv2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Query Account Information](actions/query-account-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aPITemplate/actions/query-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Query Account Information](actions/query-account-information.md) | read | Retrieves account information from API Template. |

### Generated Object

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Object](actions/delete-object.md) | delete | Deletes an existing generated object from API Template. |
| [List Generated Objects](actions/list-generated-objects.md) | read | Retrieves generated objects from API Template. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Create Image](actions/create-image.md) | create | Creates an image in API Template. |

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Create PDF](actions/create-pdf.md) | create | Creates a PDF in API Template. |
| [Create PDF From HTML](actions/create-pdf-from-html.md) | create | Creates a PDF from HTML in API Template. |
| [Create PDF From URL](actions/create-pdf-from-url.md) | create | Creates a PDF from a URL in API Template. |
| [Merge PDFs](actions/merge-pdfs.md) | create | Creates a merged PDF from multiple PDFs in API Template. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a PDF template from API Template. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from API Template. |
| [Update PDF Template](actions/update-pdf-template.md) | update | Updates an existing PDF template in API Template. |

