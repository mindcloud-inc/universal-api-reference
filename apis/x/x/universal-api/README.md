# <img src="https://mindcloud.imgix.net/apps/icons/x_1772680913587.png" alt="X logo" width="28" height="28"> X: Universal API

X (formerly Twitter) API integration for posting and managing content.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/x/latest
- **Category:** Marketing
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://x.com
- **Vendor API docs:** https://docs.x.com/x-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/x/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [Append Media Upload](actions/append-media-upload.md) | update |  |
| [Finalize Media Upload](actions/finalize-media-upload.md) | update |  |
| [Get Media Upload Status](actions/get-media-upload-status.md) | read |  |
| [Initialize Media Upload](actions/initialize-media-upload.md) | create |  |
| [Upload Media](actions/upload-media.md) | create |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read |  |

