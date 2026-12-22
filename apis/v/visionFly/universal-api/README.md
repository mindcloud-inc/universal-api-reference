# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-30-174213_1774903364744.png" alt="VisionFly logo" width="28" height="28"> VisionFly: Universal API

Upload, transform, and generate responsive image source sets with VisionFly's image optimization API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/visionFly/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://visionfly.ai
- **Vendor API docs:** https://api.visionfly.ai/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test API Key](actions/test-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/visionFly/actions/test-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Api

| Action | Operation | Description |
| --- | --- | --- |
| [Get Root Info](actions/get-root-info.md) | read | Retrieves API details from VisionFly. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Test API Key](actions/test-api-key.md) | read | Retrieves authentication details from VisionFly. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Image from CDN](actions/delete-image-from-cdn.md) | delete | Deletes an image from the VisionFly CDN. |
| [Delete Multiple Images](actions/delete-multiple-images.md) | delete | Deletes multiple images from the VisionFly CDN. |
| [List User Images](actions/list-user-images.md) | read | Retrieves user images from the VisionFly CDN. |
| [Serve CDN Image](actions/serve-cdn-image.md) | read | Retrieves an image from the VisionFly CDN. |
| [Upload Image to CDN](actions/upload-image-to-cdn.md) | create | Uploads an image to the VisionFly CDN. |

### Passport Specs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Passport Photo Specifications](actions/get-passport-photo-specifications.md) | read | Retrieves passport photo specifications from VisionFly. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plans](actions/get-plans.md) | read | Retrieves subscription plans from VisionFly. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from VisionFly. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Retrieves the current service status from VisionFly. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage Statistics](actions/get-usage-statistics.md) | read | Retrieves usage statistics from VisionFly. |

