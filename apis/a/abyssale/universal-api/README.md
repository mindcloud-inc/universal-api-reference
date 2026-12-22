# <img src="https://images.mindcloud.co/apps/icons/picto-holder-forest_1774555690509.png" alt="Abyssale logo" width="28" height="28"> Abyssale: Universal API

Create, generate, and manage branded designs and image exports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/abyssale/latest
- **Category:** Marketing
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.abyssale.com
- **Vendor API docs:** https://developers.abyssale.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Fonts](actions/get-fonts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abyssale/actions/get-fonts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Design

| Action | Operation | Description |
| --- | --- | --- |
| [Get Design Details](actions/get-design-details.md) | read | Retrieves design details from Abyssale. |
| [Get Design Details Advanced](actions/get-design-details-advanced.md) | read | Retrieves detailed design information from Abyssale. |
| [List Designs](actions/list-designs.md) | read | Retrieves designs from Abyssale. |
| [List Designs By Category](actions/list-designs-by-category.md) | read | Retrieves designs from Abyssale by category. |
| [List Designs By Type](actions/list-designs-by-type.md) | read | Retrieves designs from Abyssale by type. |

### Design Format

| Action | Operation | Description |
| --- | --- | --- |
| [Get Design Format Details](actions/get-design-format-details.md) | read | Retrieves design format details from Abyssale. |

### Duplication Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get Duplication Request Status](actions/get-duplication-request-status.md) | read | Retrieves a template duplication request status from Abyssale. |

### Dynamic Image

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dynamic Image URL](actions/create-dynamic-image-url.md) | create | Creates a dynamic image URL in Abyssale. |

### Export Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Banner Export ZIP](actions/create-banner-export-zip.md) | create | Exports Abyssale banners as a ZIP archive. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File](actions/get-file.md) | read | Retrieves a generated file from Abyssale. |

### Font

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fonts](actions/get-fonts.md) | read | Retrieves available fonts from Abyssale. |

### Generated Image

| Action | Operation | Description |
| --- | --- | --- |
| [Generate New Visual Version](actions/generate-new-visual-version.md) | create | Generates a new visual variation in Abyssale. |
| [Generate Single Image](actions/generate-single-image.md) | create | Generates a single image in Abyssale. |

### Generation Request

| Action | Operation | Description |
| --- | --- | --- |
| [Generate All Formats For A Design](actions/generate-all-formats-for-a-design.md) | create | Generates multi-format assets asynchronously in Abyssale. |
| [Generate Animated GIFs](actions/generate-animated-gifs.md) | create | Generates animated GIFs asynchronously in Abyssale. |
| [Generate Async Visual Version](actions/generate-async-visual-version.md) | create | Generates a visual variation asynchronously in Abyssale. |
| [Generate HTML5 Banner Ads](actions/generate-html5-banner-ads.md) | create | Generates HTML5 banner ads asynchronously in Abyssale. |
| [Generate MP4 Videos](actions/generate-mp4-videos.md) | create | Generates MP4 videos asynchronously in Abyssale. |
| [Generate Multi-Page Printable PDF](actions/generate-multi-page-printable-pdf.md) | create | Generates a multi-page printable PDF in Abyssale. |
| [Generate Printable PDF Batch](actions/generate-printable-pdf-batch.md) | create | Generates printable PDFs asynchronously in Abyssale. |
| [Poll Async Generation Request](actions/poll-async-generation-request.md) | read | Retrieves an async generation request status from Abyssale. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Abyssale. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Abyssale. |

### Workspace Template

| Action | Operation | Description |
| --- | --- | --- |
| [Duplicate Workspace Template](actions/duplicate-workspace-template.md) | create | Duplicates a workspace template into an Abyssale project. |
| [Duplicate Workspace Template With Custom Name](actions/duplicate-workspace-template-with-custom-name.md) | create | Duplicates a workspace template into an Abyssale project with a custom name. |

