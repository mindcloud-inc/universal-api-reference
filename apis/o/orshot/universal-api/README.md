# <img src="https://images.mindcloud.co/apps/icons/orshot_1775502551687.png" alt="Orshot logo" width="28" height="28"> Orshot: Universal API

Generate renders, manage templates, and manage workspace assets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/orshot/latest
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://orshot.com
- **Vendor API docs:** https://orshot.com/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Profile and Workspaces](actions/get-profile-and-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orshot/actions/get-profile-and-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Add Brand Color](actions/add-brand-color.md) | create |  |
| [Delete Brand Asset Image](actions/delete-brand-asset-image.md) | delete |  |
| [Delete Brand Color](actions/delete-brand-color.md) | delete |  |
| [Delete Brand Video](actions/delete-brand-video.md) | delete |  |
| [Get Brand Asset Images](actions/get-brand-asset-images.md) | read |  |
| [Get Brand Colors](actions/get-brand-colors.md) | read |  |
| [Get Brand Fonts](actions/get-brand-fonts.md) | read |  |
| [Get Brand Videos](actions/get-brand-videos.md) | read |  |
| [Update Brand Asset Image Tags](actions/update-brand-asset-image-tags.md) | update |  |
| [Update Brand Color Tags](actions/update-brand-color-tags.md) | update |  |
| [Update Brand Video Tags](actions/update-brand-video-tags.md) | update |  |
| [Upload Brand Asset Image](actions/upload-brand-asset-image.md) | create |  |
| [Upload Brand Video](actions/upload-brand-video.md) | create |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Signed URL](actions/generate-signed-url.md) | create |  |
| [Render from a Utility Template](actions/render-from-a-utility-template.md) | create |  |
| [Render from Studio Template](actions/render-from-studio-template.md) | create |  |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Studio Template](actions/delete-studio-template.md) | delete |  |
| [Get All Studio Templates](actions/get-all-studio-templates.md) | read |  |
| [Get Studio Template](actions/get-studio-template.md) | read |  |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile and Workspaces](actions/get-profile-and-workspaces.md) | read |  |

