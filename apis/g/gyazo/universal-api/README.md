# <img src="https://images.mindcloud.co/apps/icons/gyazo-icon_1775760185283.png" alt="Gyazo logo" width="28" height="28"> Gyazo: Universal API

Gyazo is an image and screen capture sharing service. Connect Gyazo to list, search, upload, inspect, and delete images from a user account.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gyazo/latest
- **Category:** Content & Files / Storage
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gyazo.com
- **Vendor API docs:** https://gyazo.com/api/docs/user

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gyazo/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Image](actions/delete-image.md) | delete | Deletes an existing image from Gyazo. |
| [Get Image](actions/get-image.md) | read | Retrieves an image from Gyazo. |
| [Get Image OEmbed](actions/get-image-o-embed.md) | read | Retrieves oEmbed data for a Gyazo image. |
| [List Images](actions/list-images.md) | read | Retrieves images from Gyazo. |
| [Search Images](actions/search-images.md) | read | Finds images in Gyazo by search query. |
| [Upload Image](actions/upload-image.md) | create | Uploads a new image to Gyazo. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Gyazo. |

