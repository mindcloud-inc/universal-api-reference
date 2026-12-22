# <img src="https://images.mindcloud.co/apps/icons/pirsonal_1776788051515.png" alt="Pirsonal logo" width="28" height="28"> Pirsonal: Universal API

Pirsonal is a cloud video personalization and rendering platform for creating templates, generating personalized videos, managing media, and retrieving video outputs through its JSON-RPC API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pirsonal/latest
- **Category:** Communication / Video Communications
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.pirsonal.com
- **Vendor API docs:** https://app.pirsonal.com/docAPI

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pirsonal/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Media Pattern](actions/apply-media-pattern.md) | update | Applies a pattern to existing media in Pirsonal. |
| [Delete Media](actions/delete-media.md) | delete | Deletes an existing media item from Pirsonal. |
| [List Media](actions/list-media.md) | read | Retrieves media items from your Pirsonal account. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in Pirsonal. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from Pirsonal. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from your Pirsonal account. |
| [Set Template Status](actions/set-template-status.md) | update | Updates the status of an existing template in Pirsonal. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Pirsonal. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video From Template](actions/create-video-from-template.md) | create | Creates a new video from a Pirsonal template. |
| [Delete Video](actions/delete-video.md) | delete | Deletes an existing video from Pirsonal. |
| [Get Video](actions/get-video.md) | read | Retrieves video details from your Pirsonal account. |
| [List Template Videos](actions/list-template-videos.md) | read | Retrieves videos created from a Pirsonal template. |
| [Update Video](actions/update-video.md) | update | Updates an existing video in your Pirsonal account. |
| [Update Video Metadata](actions/update-video-metadata.md) | update | Updates metadata for an existing video in Pirsonal. |

### Video Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pirsonal Video Link](actions/get-pirsonal-video-link.md) | read | Retrieves a downloadable Pirsonal link for a video. |
| [List Video Links](actions/list-video-links.md) | read | Retrieves downloadable links for a Pirsonal video. |

