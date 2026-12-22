# <img src="https://images.mindcloud.co/apps/icons/placid_1773785001146.png" alt="Placid logo" width="28" height="28"> Placid: Universal API

Generate images, PDFs, and videos from templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/placid/latest
- **Category:** Marketing
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://placid.app
- **Vendor API docs:** https://placid.app/docs/2.0/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/placid/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Placid. |
| [Delete Collection](actions/delete-collection.md) | delete | Deletes an existing collection from Placid. |
| [Get Collection](actions/get-collection.md) | read | Retrieves a collection from Placid. |
| [List Collections](actions/list-collections.md) | read | Retrieves collections from Placid. |
| [Update Collection](actions/update-collection.md) | update | Updates an existing collection in Placid. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Create Image](actions/create-image.md) | create | Creates a new image in Placid from a template. |
| [Delete Image](actions/delete-image.md) | delete | Deletes an image render from Placid. |
| [Get Image](actions/get-image.md) | read | Retrieves an image render from Placid. |

### Media File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Media](actions/upload-media.md) | create | Uploads media to Placid and returns reusable file URLs. |

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Create PDF](actions/create-pdf.md) | create | Creates a new PDF in Placid from template pages. |
| [Delete PDF](actions/delete-pdf.md) | delete | Deletes a PDF render from Placid. |
| [Get PDF](actions/get-pdf.md) | read | Retrieves a PDF render from Placid. |
| [Merge PDFs](actions/merge-pdfs.md) | create | Merges PDFs in Placid from source URLs. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in Placid. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from Placid. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Placid. |
| [List Templates](actions/list-templates.md) | read | Finds templates in Placid by collection, title, or tag. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Placid. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video](actions/create-video.md) | create | Creates a new video in Placid from template clips. |
| [Delete Video](actions/delete-video.md) | delete | Deletes a video render from Placid. |
| [Get Video](actions/get-video.md) | read | Retrieves a video render from Placid. |

