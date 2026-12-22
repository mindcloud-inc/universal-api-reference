# <img src="https://images.mindcloud.co/apps/icons/free-linkedin-icon-130-thumb_1772232451132.png" alt="LinkedIn logo" width="28" height="28"> LinkedIn: Universal API

Manage organization posts, comments, images, and profile data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/linkedin/latest
- **Category:** Marketing / Social Media
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.linkedin.com
- **Vendor API docs:** https://learn.microsoft.com/en-us/linkedin/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedin/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Finalize Video Upload](actions/finalize-video-upload.md) | update | Finalizes a video upload in LinkedIn. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from LinkedIn. |
| [Get Image](actions/get-image.md) | read | Retrieves an image from LinkedIn. |
| [Get Video](actions/get-video.md) | read | Retrieves a video from LinkedIn. |
| [Initialize Document Upload](actions/initialize-document-upload.md) | create | Initializes a document upload in LinkedIn. |
| [Initialize Image Upload](actions/initialize-image-upload.md) | create | Initializes an image upload in LinkedIn. |
| [Initialize Video Upload](actions/initialize-video-upload.md) | create | Initializes a video upload in LinkedIn. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a new post in LinkedIn. |
| [Delete Post](actions/delete-post.md) | delete | Deletes an existing post from LinkedIn. |
| [Update Post](actions/update-post.md) | update | Updates an existing post in LinkedIn. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read | Retrieves the authenticated user's profile from LinkedIn. |

