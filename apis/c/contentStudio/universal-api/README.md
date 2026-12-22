# <img src="https://images.mindcloud.co/apps/icons/content-studio_1775657745466.png" alt="ContentStudio logo" width="28" height="28"> ContentStudio: Universal API

Create, schedule, publish, and analyze social content

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/contentStudio/latest
- **Category:** Marketing
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://contentstudio.io
- **Vendor API docs:** https://api-prod.contentstudio.io/guide

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contentStudio/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns for a workspace from ContentStudio. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment to Post](actions/add-comment-to-post.md) | create | Adds a comment or internal note to a ContentStudio post. |
| [List Post Comments](actions/list-post-comments.md) | read | Retrieves comments for a post from ContentStudio. |

### Content Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Content Categories](actions/list-content-categories.md) | read | Retrieves content categories for a workspace from ContentStudio. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [List Labels](actions/list-labels.md) | read | Retrieves labels for a workspace from ContentStudio. |

### Media Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Media Assets](actions/list-media-assets.md) | read | Retrieves media assets for a workspace from ContentStudio. |
| [Upload Media](actions/upload-media.md) | create | Creates a media asset in a ContentStudio workspace. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a new social media post in ContentStudio. |
| [Delete Post](actions/delete-post.md) | delete | Deletes a social media post from ContentStudio, optionally deleting it from platforms. |
| [List Posts](actions/list-posts.md) | read | Retrieves social media posts for a ContentStudio workspace. |

### Post Approval

| Action | Operation | Description |
| --- | --- | --- |
| [Approve or Reject Post](actions/approve-or-reject-post.md) | update | Approves or rejects a post under review in ContentStudio. |

### Social Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Social Accounts](actions/list-social-accounts.md) | read | Retrieves social accounts for a workspace from ContentStudio. |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members for a workspace from ContentStudio. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated user from ContentStudio. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces for the authenticated user from ContentStudio. |

