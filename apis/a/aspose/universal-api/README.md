# <img src="https://images.mindcloud.co/apps/icons/favicon-16_1775507404095.png" alt="Aspose logo" width="28" height="28"> Aspose: Universal API

Use Aspose Cloud APIs to create, convert, render, and manipulate documents, presentations, images, and other file formats.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aspose/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.aspose.cloud/products/
- **Vendor API docs:** https://docs.aspose.cloud/slides/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Information](actions/get-api-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspose/actions/get-api-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Document Property

| Action | Operation | Description |
| --- | --- | --- |
| [Add Custom Properties](actions/add-custom-properties.md) | create | Creates custom document properties in Aspose. |
| [Delete Document Property](actions/delete-document-property.md) | delete | Deletes a document property from a presentation in Aspose. |
| [Get Document Property](actions/get-document-property.md) | read | Retrieves a document property from a presentation in Aspose. |
| [List Document Properties](actions/list-document-properties.md) | read | Retrieves document properties from a presentation in Aspose. |
| [Update Document Property](actions/update-document-property.md) | update | Updates a document property in a presentation in Aspose. |

### Placeholder

| Action | Operation | Description |
| --- | --- | --- |
| [List Slide Placeholders](actions/list-slide-placeholders.md) | read | Retrieves placeholders from a slide in Aspose. |

### Presentation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Presentation](actions/create-presentation.md) | create | Creates a new presentation in Aspose. |
| [Get Presentation](actions/get-presentation.md) | read | Retrieves details for a presentation in Aspose. |

### Shape

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shape](actions/create-shape.md) | create | Creates a new shape in a slide in Aspose. |
| [Delete Shape](actions/delete-shape.md) | delete | Deletes a shape from a slide in Aspose. |
| [Get Shape](actions/get-shape.md) | read | Retrieves a shape from a slide in Aspose. |
| [List Shapes](actions/list-shapes.md) | read | Retrieves shapes from a slide in Aspose. |

### Slide

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Slide](actions/copy-slide.md) | create | Copies slides within a presentation in Aspose. |
| [Create Slide](actions/create-slide.md) | create | Creates a new slide in a presentation in Aspose. |
| [Delete Slide](actions/delete-slide.md) | delete | Deletes a slide from a presentation in Aspose. |
| [Delete Slides](actions/delete-slides.md) | delete | Deletes existing slides from a presentation in Aspose. |
| [Get Slide](actions/get-slide.md) | read | Retrieves a slide from a presentation in Aspose. |
| [List Slides](actions/list-slides.md) | read | Retrieves slides from a presentation in Aspose. |
| [Move Slide](actions/move-slide.md) | update | Moves a slide within a presentation in Aspose. |

### Slides Api

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Information](actions/get-api-information.md) | read | Retrieves Slides API information from Aspose. |

### Text Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Presentation Text Items](actions/list-presentation-text-items.md) | read | Retrieves text items from a presentation in Aspose. |
| [List Slide Text Items](actions/list-slide-text-items.md) | read | Retrieves text items from a slide in Aspose. |
| [Replace Presentation Text](actions/replace-presentation-text.md) | update | Replaces text throughout a presentation in Aspose. |
| [Replace Slide Text](actions/replace-slide-text.md) | update | Replaces text within a slide in Aspose. |

