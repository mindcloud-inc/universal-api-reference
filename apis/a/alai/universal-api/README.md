# <img src="https://images.mindcloud.co/apps/icons/alai_1775511661890.png" alt="Alai logo" width="28" height="28"> Alai: Universal API

Create, export, and manage presentations with Alai

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/alai/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getalai.com
- **Vendor API docs:** https://docs.getalai.com/api/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Themes](actions/list-themes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alai/actions/list-themes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Presentation](actions/export-presentation.md) | create | Creates an async presentation export in Alai. |

### Generation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Generation Status](actions/get-generation-status.md) | read | Retrieves async operation status from Alai. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Images](actions/upload-images.md) | create | Uploads images to Alai and returns image IDs. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Verify API Key](actions/verify-api-key.md) | read | Verifies API key access to Alai. |

### Presentation

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Presentation](actions/delete-presentation.md) | delete | Permanently deletes a presentation from Alai. |
| [Generate Presentation](actions/generate-presentation.md) | create | Creates an async presentation generation in Alai from text input. |
| [List Presentations](actions/list-presentations.md) | read | Retrieves presentations owned by the authenticated Alai user. |

### Slide

| Action | Operation | Description |
| --- | --- | --- |
| [Create Slide](actions/create-slide.md) | create | Creates an async slide generation in an Alai presentation. |
| [Delete Slide](actions/delete-slide.md) | delete | Permanently deletes a slide from an Alai presentation. |

### Theme

| Action | Operation | Description |
| --- | --- | --- |
| [List Themes](actions/list-themes.md) | read | Retrieves theme IDs and names from Alai. |

### Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Transcripts](actions/extract-transcripts.md) | create | Creates an async transcript extraction for an Alai presentation. |

