# <img src="https://images.mindcloud.co/apps/icons/id-gfvf-wk-l-logos_1775677717048.jpeg" alt="RICOH360 Tours logo" width="28" height="28"> RICOH360 Tours: Universal API

Manage RICOH360 tours, teams, and virtual tour data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rICOH360Tours/latest
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ricoh360.com/tours
- **Vendor API docs:** https://docs.ricoh360.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Team By API Key](actions/get-team-by-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rICOH360Tours/actions/get-team-by-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### 360 Viewer Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Get 360 Viewer Asset](actions/get-360-viewer-asset.md) | read |  |

### Ai Image Enhancement

| Action | Operation | Description |
| --- | --- | --- |
| [Run AI Image Enhancement](actions/run-ai-image-enhancement.md) | update |  |

### Ai Video

| Action | Operation | Description |
| --- | --- | --- |
| [Run AI Video Maker](actions/run-ai-video-maker.md) | create |  |

### Ai Virtual Staging

| Action | Operation | Description |
| --- | --- | --- |
| [Run AI Virtual Staging](actions/run-ai-virtual-staging.md) | create |  |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Image Blur](actions/apply-image-blur.md) | update |  |
| [Generate Cubic Projection](actions/generate-cubic-projection.md) | update |  |
| [Generate Thumbnail](actions/generate-thumbnail.md) | update |  |
| [Search Media Assets](actions/search-media-assets.md) | read |  |
| [Select AI Video Source Scenes](actions/select-ai-video-source-scenes.md) | create |  |
| [Store Media Asset](actions/store-media-asset.md) | create |  |
| [Sync Device Photos](actions/sync-device-photos.md) | update |  |
| [Sync Device Videos](actions/sync-device-videos.md) | update |  |

### Auto Image Cropping

| Action | Operation | Description |
| --- | --- | --- |
| [Run Auto Image Cropping](actions/run-auto-image-cropping.md) | create |  |

### Floor Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Floor Plan](actions/generate-floor-plan.md) | create |  |

### Floor Plan Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Floor Plan](actions/export-floor-plan.md) | read |  |

### Floor Plan Room Mapping

| Action | Operation | Description |
| --- | --- | --- |
| [Map Floor Plan Rooms](actions/map-floor-plan-rooms.md) | create |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Embedded Tour Code](actions/get-embedded-tour-code.md) | read |  |
| [Get Portal Tour URL](actions/get-portal-tour-url.md) | read |  |
| [Get Tour Neighbourhood Map](actions/get-tour-neighbourhood-map.md) | read |  |
| [Publish Virtual Tour](actions/publish-virtual-tour.md) | update |  |
| [Reorder Tour Rooms](actions/reorder-tour-rooms.md) | update |  |
| [Share Tour To Facebook](actions/share-tour-to-facebook.md) | create |  |
| [Share Virtual Tour](actions/share-virtual-tour.md) | create |  |
| [Update Custom Branding](actions/update-custom-branding.md) | update |  |
| [Update Virtual Business Card](actions/update-virtual-business-card.md) | update |  |

### Scene Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scene Annotation](actions/create-scene-annotation.md) | create |  |
| [Update Scene Annotation](actions/update-scene-annotation.md) | update |  |

### Scene Label

| Action | Operation | Description |
| --- | --- | --- |
| [Update Scene Label](actions/update-scene-label.md) | update |  |

### Staged Image Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Staged Images](actions/import-staged-images.md) | create |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team By API Key](actions/get-team-by-api-key.md) | read |  |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Team Member](actions/invite-team-member.md) | create |  |
| [List Team Members](actions/list-team-members.md) | read |  |

### Tour 2d Image

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Tour 2D Image](actions/upload-tour-2d-image.md) | create |  |

### Tour 360 Image

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Tour 360 Image](actions/upload-tour-360-image.md) | create |  |

### Virtual Tour

| Action | Operation | Description |
| --- | --- | --- |
| [Create Virtual Tour](actions/create-virtual-tour.md) | create |  |
| [Get Virtual Tour](actions/get-virtual-tour.md) | read |  |
| [List Virtual Tours](actions/list-virtual-tours.md) | read |  |
| [Update Virtual Tour](actions/update-virtual-tour.md) | update |  |

### Virtual Tour Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Virtual Tour Analytics](actions/get-virtual-tour-analytics.md) | read |  |

### Walk-through Path

| Action | Operation | Description |
| --- | --- | --- |
| [Create Walk-Through Path](actions/create-walk-through-path.md) | create |  |
| [Update Walk-Through Path](actions/update-walk-through-path.md) | update |  |

