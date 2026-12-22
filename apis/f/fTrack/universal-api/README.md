# <img src="https://images.mindcloud.co/apps/icons/f-track_1776278770935.png" alt="FTrack logo" width="28" height="28"> FTrack: Universal API

ftrack is a production tracking and asset management platform for creative teams. This app connects to the ftrack API for querying and mutating workspace data through the documented /api operation surface.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fTrack/latest
- **Category:** Productivity / Project Management
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ftrack.com
- **Vendor API docs:** https://developer.ftrack.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Query Server Information](actions/query-server-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fTrack/actions/query-server-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Check Permissions](actions/check-permissions.md) | read | Checks permissions in FTrack for an entity. |
| [Complete Multipart Upload](actions/complete-multipart-upload.md) | create | Completes a multipart upload in FTrack. |
| [Convert Entity Type](actions/convert-entity-type.md) | update | Converts an entity type in FTrack. |
| [Create Entity](actions/create-entity.md) | create | Creates an entity in FTrack. |
| [CSV Import Delayed Job](actions/csv-import-delayed-job.md) | create | Creates a CSV import delayed job in FTrack. |
| [Delete Delayed Job](actions/delete-delayed-job.md) | delete | Deletes a delayed job from FTrack. |
| [Delete Entity](actions/delete-entity.md) | delete | Deletes an entity from FTrack. |
| [Encode Media](actions/encode-media.md) | create | Creates a media encoding job in FTrack. |
| [Export Review Session Feedback](actions/export-review-session-feedback.md) | create | Creates a review session feedback export in FTrack. |
| [Generate Signed URL](actions/generate-signed-url.md) | read | Generates a signed URL in FTrack. |
| [Get Storage Usage](actions/get-storage-usage.md) | read | Retrieves storage usage from FTrack. |
| [Get Upload Metadata](actions/get-upload-metadata.md) | read | Retrieves upload metadata from FTrack. |
| [Parse Query](actions/parse-query.md) | read | Parses a query expression in FTrack. |
| [Query Entities](actions/query-entities.md) | read | Retrieves entities from FTrack using an expression. |
| [Query Schemas](actions/query-schemas.md) | read | Retrieves entity schemas from FTrack. |
| [Query Server Information](actions/query-server-information.md) | read | Retrieves server information from FTrack. |
| [Search Entities](actions/search-entities.md) | read | Searches entities in FTrack by terms and entity type. |
| [Send Review Session Invite](actions/send-review-session-invite.md) | create | Creates a review session invite in FTrack. |
| [Update Entity](actions/update-entity.md) | update | Updates an entity in FTrack. |

